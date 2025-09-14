# Security Specification: Frieght Agent Authentication

## Overview

This document defines the security architecture for authentication in the Frieght Agent Android application, implementing OAuth2 with PKCE for secure user authentication via Google accounts while maintaining strict security boundaries and data protection standards.

## Authentication Architecture

### OAuth2 PKCE Flow (RFC 8252)

**Implementation**: Native app OAuth2 with Proof Key for Code Exchange (PKCE)
**Provider**: Google OAuth2 (`accounts.google.com`)
**Flow Type**: Authorization Code with PKCE extension
**Browser**: System browser (not embedded WebView)

#### Configuration Parameters

```
Provider: accounts.google.com
Authorization Endpoint: https://accounts.google.com/o/oauth2/v2/auth
Token Endpoint: https://oauth2.googleapis.com/token
UserInfo Endpoint: https://www.googleapis.com/oauth2/v2/userinfo
Redirect URI: com.freightagent.app:/oauth2redirect
Client ID: com.freightagent.app-client-id
Scopes: openid,profile,email
Response Type: code
Code Challenge Method: S256
```

### Security Principles

1. **No Embedded Secrets**: Client credentials never stored in APK
2. **PKCE Required**: All authorization flows use PKCE for security
3. **System Browser**: Leverage Android's secure browser for OAuth
4. **Secure Storage**: Tokens stored using Android security best practices
5. **Server-Side Delegation**: Services requiring secrets use server-side token exchange

## Authentication Flow Implementation

### Step 1: PKCE Code Generation

```kotlin
// Security: Generate cryptographically secure PKCE parameters
class PKCEGenerator {
    private val secureRandom = SecureRandom()
    
    fun generateCodeVerifier(): String {
        val bytes = ByteArray(32)
        secureRandom.nextBytes(bytes)
        return Base64.encodeToString(bytes, Base64.URL_SAFE or Base64.NO_WRAP or Base64.NO_PADDING)
    }
    
    fun generateCodeChallenge(codeVerifier: String): String {
        val digest = MessageDigest.getInstance("SHA-256")
        val hash = digest.digest(codeVerifier.toByteArray(Charsets.UTF_8))
        return Base64.encodeToString(hash, Base64.URL_SAFE or Base64.NO_WRAP or Base64.NO_PADDING)
    }
}
```

### Step 2: Authorization Request

```kotlin
// OAuth2 Authorization Request Builder
class AuthorizationRequest {
    companion object {
        const val AUTHORIZATION_ENDPOINT = "https://accounts.google.com/o/oauth2/v2/auth"
        const val CLIENT_ID = "com.freightagent.app-client-id"
        const val REDIRECT_URI = "com.freightagent.app:/oauth2redirect"
        const val SCOPES = "openid profile email"
    }
    
    fun buildAuthorizationUri(codeVerifier: String): Uri {
        val pkceGenerator = PKCEGenerator()
        val codeChallenge = pkceGenerator.generateCodeChallenge(codeVerifier)
        
        return Uri.parse(AUTHORIZATION_ENDPOINT).buildUpon()
            .appendQueryParameter("client_id", CLIENT_ID)
            .appendQueryParameter("redirect_uri", REDIRECT_URI)
            .appendQueryParameter("response_type", "code")
            .appendQueryParameter("scope", SCOPES)
            .appendQueryParameter("code_challenge", codeChallenge)
            .appendQueryParameter("code_challenge_method", "S256")
            .appendQueryParameter("state", generateSecureState())
            .build()
    }
    
    private fun generateSecureState(): String {
        val bytes = ByteArray(16)
        SecureRandom().nextBytes(bytes)
        return Base64.encodeToString(bytes, Base64.URL_SAFE or Base64.NO_WRAP)
    }
}
```

### Step 3: System Browser Launch

```kotlin
// Launch system browser for OAuth2 authorization
class AuthenticationManager @Inject constructor(
    private val context: Context
) {
    fun startAuthFlow() {
        val codeVerifier = PKCEGenerator().generateCodeVerifier()
        // Store code verifier securely for token exchange
        storeCodeVerifier(codeVerifier)
        
        val authRequest = AuthorizationRequest()
        val authUri = authRequest.buildAuthorizationUri(codeVerifier)
        
        val intent = Intent(Intent.ACTION_VIEW, authUri).apply {
            addFlags(Intent.FLAG_ACTIVITY_NO_HISTORY)
            addFlags(Intent.FLAG_ACTIVITY_SINGLE_TOP)
        }
        
        context.startActivity(intent)
    }
}
```

### Step 4: Token Exchange

```kotlin
// Token exchange after authorization code received
class TokenExchange {
    companion object {
        const val TOKEN_ENDPOINT = "https://oauth2.googleapis.com/token"
    }
    
    suspend fun exchangeCodeForTokens(
        authorizationCode: String,
        codeVerifier: String
    ): TokenResponse {
        val request = TokenRequest(
            grant_type = "authorization_code",
            client_id = AuthorizationRequest.CLIENT_ID,
            code = authorizationCode,
            redirect_uri = AuthorizationRequest.REDIRECT_URI,
            code_verifier = codeVerifier
        )
        
        return tokenService.exchangeToken(request)
    }
}

data class TokenResponse(
    val access_token: String,
    val refresh_token: String?,
    val id_token: String?,
    val token_type: String,
    val expires_in: Int,
    val scope: String?
)
```

## Secure Token Storage

### Android Keystore Integration

```kotlin
// Secure token storage using Android Keystore + EncryptedSharedPreferences
@Singleton
class SecureTokenStorage @Inject constructor(
    @ApplicationContext private val context: Context
) {
    private val keyAlias = "frieght_agent_token_key"
    
    private val encryptedSharedPreferences: SharedPreferences by lazy {
        createEncryptedSharedPreferences()
    }
    
    private fun createEncryptedSharedPreferences(): SharedPreferences {
        // Create master key in Android Keystore
        val masterKeyAlias = MasterKeys.getOrCreate(MasterKeys.AES256_GCM_SPEC)
        
        return EncryptedSharedPreferences.create(
            "secure_tokens",
            masterKeyAlias,
            context,
            EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
            EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
        )
    }
    
    fun storeTokens(tokenResponse: TokenResponse) {
        encryptedSharedPreferences.edit {
            putString("access_token", tokenResponse.access_token)
            tokenResponse.refresh_token?.let { putString("refresh_token", it) }
            tokenResponse.id_token?.let { putString("id_token", it) }
            putLong("expires_at", System.currentTimeMillis() + (tokenResponse.expires_in * 1000))
            putString("token_type", tokenResponse.token_type)
            tokenResponse.scope?.let { putString("scope", it) }
        }
    }
    
    fun getAccessToken(): String? {
        val token = encryptedSharedPreferences.getString("access_token", null)
        val expiresAt = encryptedSharedPreferences.getLong("expires_at", 0)
        
        return if (System.currentTimeMillis() < expiresAt) {
            token
        } else {
            // Token expired, trigger refresh
            refreshTokenIfAvailable()
        }
    }
    
    fun getRefreshToken(): String? {
        return encryptedSharedPreferences.getString("refresh_token", null)
    }
    
    fun clearTokens() {
        encryptedSharedPreferences.edit().clear().apply()
    }
    
    private fun refreshTokenIfAvailable(): String? {
        val refreshToken = getRefreshToken()
        return if (refreshToken != null) {
            // Trigger refresh flow
            null // Return null to force re-authentication for now
        } else {
            null
        }
    }
}
```

### Enhanced Security Storage (Advanced)

```kotlin
// Additional security layer with biometric authentication
class BiometricTokenStorage @Inject constructor(
    private val secureTokenStorage: SecureTokenStorage,
    private val biometricManager: BiometricManager,
    private val context: Context
) {
    private val cryptoObject = createCryptoObject()
    
    fun storeTokensWithBiometric(
        tokenResponse: TokenResponse,
        callback: BiometricPrompt.AuthenticationCallback
    ) {
        if (biometricManager.canAuthenticate(BiometricManager.Authenticators.BIOMETRIC_STRONG) == BiometricManager.BIOMETRIC_SUCCESS) {
            val biometricPrompt = createBiometricPrompt(callback)
            val promptInfo = createPromptInfo()
            
            biometricPrompt.authenticate(promptInfo, cryptoObject)
        } else {
            // Fall back to secure storage without biometric
            secureTokenStorage.storeTokens(tokenResponse)
        }
    }
    
    private fun createCryptoObject(): BiometricPrompt.CryptoObject {
        val keyGenerator = KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
        val keyGenParameterSpec = KeyGenParameterSpec.Builder(
            "biometric_key",
            KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
        )
            .setBlockModes(KeyProperties.BLOCK_MODE_CBC)
            .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_PKCS7)
            .setUserAuthenticationRequired(true)
            .setUserAuthenticationTypes(KeyProperties.AUTH_BIOMETRIC_STRONG)
            .setUserAuthenticationValidityDurationSeconds(30)
            .build()
        
        keyGenerator.init(keyGenParameterSpec)
        val secretKey = keyGenerator.generateKey()
        
        val cipher = Cipher.getInstance("AES/CBC/PKCS7Padding")
        cipher.init(Cipher.ENCRYPT_MODE, secretKey)
        
        return BiometricPrompt.CryptoObject(cipher)
    }
}
```

## Server-Side Token Exchange Architecture

### Backend Service Integration

```kotlin
// Server-side proxy for services requiring client secrets
interface BackendAuthService {
    @POST("api/v1/auth/exchange")
    suspend fun exchangeForServiceToken(
        @Body request: ServiceTokenRequest
    ): ServiceTokenResponse
    
    @POST("api/v1/auth/revoke")
    suspend fun revokeAllTokens(
        @Body request: RevokeRequest
    ): Response<Unit>
}

data class ServiceTokenRequest(
    val access_token: String,
    val service: String, // e.g., "firebase", "analytics"
    val requested_scopes: List<String>
)

data class ServiceTokenResponse(
    val service_token: String,
    val expires_in: Int,
    val service: String
)
```

### Security Boundary Enforcement

```kotlin
// Enforce security boundaries for different services
class ServiceTokenManager @Inject constructor(
    private val secureTokenStorage: SecureTokenStorage,
    private val backendAuthService: BackendAuthService
) {
    
    suspend fun getServiceToken(service: String, scopes: List<String>): Result<String> {
        val accessToken = secureTokenStorage.getAccessToken()
            ?: return Result.failure(Exception("No access token available"))
        
        return try {
            val request = ServiceTokenRequest(
                access_token = accessToken,
                service = service,
                requested_scopes = scopes
            )
            
            val response = backendAuthService.exchangeForServiceToken(request)
            Result.success(response.service_token)
        } catch (e: Exception) {
            Log.w(TAG, "Service token exchange failed for service: $service", e)
            Result.failure(e)
        }
    }
}
```

## PII Logging and Data Protection

### Log Redaction Rules

```kotlin
// Comprehensive PII redaction for logging
class SecureLogger {
    companion object {
        private val PII_PATTERNS = mapOf(
            "email" to Regex("""[\w._%+-]+@[\w.-]+\.[A-Za-z]{2,}"""),
            "phone" to Regex("""\+?[\d\s\-\(\)]{10,}"""),
            "ssn" to Regex("""\d{3}-?\d{2}-?\d{4}"""),
            "credit_card" to Regex("""\d{4}[\s\-]?\d{4}[\s\-]?\d{4}[\s\-]?\d{4}"""),
            "access_token" to Regex("""(access_token|bearer)\s*[:=]\s*[\w\-._~+/]+=*""", RegexOption.IGNORE_CASE),
            "refresh_token" to Regex("""refresh_token\s*[:=]\s*[\w\-._~+/]+=*""", RegexOption.IGNORE_CASE),
            "authorization" to Regex("""authorization:\s*bearer\s+[\w\-._~+/]+=*""", RegexOption.IGNORE_CASE)
        )
        
        private const val REDACTED_PLACEHOLDER = "[REDACTED]"
    }
    
    fun redactPII(message: String): String {
        var redacted = message
        
        PII_PATTERNS.forEach { (type, pattern) ->
            redacted = pattern.replace(redacted) { matchResult ->
                when (type) {
                    "email" -> {
                        val email = matchResult.value
                        val parts = email.split("@")
                        if (parts.size == 2) {
                            "${parts[0].take(2)}***@${parts[1]}"
                        } else {
                            REDACTED_PLACEHOLDER
                        }
                    }
                    "phone" -> {
                        val phone = matchResult.value
                        "${phone.take(3)}***${phone.takeLast(2)}"
                    }
                    else -> REDACTED_PLACEHOLDER
                }
            }
        }
        
        return redacted
    }
    
    fun logSecurely(tag: String, level: LogLevel, message: String) {
        val redactedMessage = redactPII(message)
        when (level) {
            LogLevel.DEBUG -> Log.d(tag, redactedMessage)
            LogLevel.INFO -> Log.i(tag, redactedMessage)
            LogLevel.WARN -> Log.w(tag, redactedMessage)
            LogLevel.ERROR -> Log.e(tag, redactedMessage)
        }
    }
}

enum class LogLevel {
    DEBUG, INFO, WARN, ERROR
}
```

### Telemetry Data Boundaries

```kotlin
// Define telemetry boundaries and data classification
data class TelemetryEvent(
    val event_name: String,
    val timestamp: Long = System.currentTimeMillis(),
    val properties: Map<String, Any>,
    val pii_classification: PIIClassification = PIIClassification.NONE
)

enum class PIIClassification {
    NONE,           // No PII - safe to log and transmit
    INTERNAL_ONLY,  // Internal identifiers only - log but don't transmit
    RESTRICTED,     // Contains PII - log with redaction only
    FORBIDDEN       // Must not be logged or transmitted
}

class TelemetryManager @Inject constructor(
    private val secureLogger: SecureLogger
) {
    
    fun logEvent(event: TelemetryEvent) {
        when (event.pii_classification) {
            PIIClassification.NONE -> {
                // Safe to log and transmit
                logAndTransmit(event)
            }
            PIIClassification.INTERNAL_ONLY -> {
                // Log locally but don't transmit
                logLocally(event)
            }
            PIIClassification.RESTRICTED -> {
                // Log with redaction
                val redactedEvent = redactEventPII(event)
                logLocally(redactedEvent)
            }
            PIIClassification.FORBIDDEN -> {
                // Log event occurrence only, no data
                secureLogger.logSecurely(
                    "Telemetry", 
                    LogLevel.INFO, 
                    "Event recorded: ${event.event_name} (data not logged due to PII restrictions)"
                )
            }
        }
    }
    
    private fun redactEventPII(event: TelemetryEvent): TelemetryEvent {
        val redactedProperties = event.properties.mapValues { (key, value) ->
            if (isPIIProperty(key)) {
                "[REDACTED]"
            } else {
                secureLogger.redactPII(value.toString())
            }
        }
        
        return event.copy(properties = redactedProperties)
    }
    
    private fun isPIIProperty(key: String): Boolean {
        val piiKeys = setOf(
            "user_id", "email", "phone", "name", "address",
            "access_token", "refresh_token", "id_token"
        )
        return piiKeys.any { key.contains(it, ignoreCase = true) }
    }
}
```

## Credential Rotation and Token Management

### Credential Rotation Runbook

#### 1. Google OAuth Client Rotation

**Frequency**: Every 90 days or upon security incident

**Steps**:
1. **Generate New Client Credentials**
   ```bash
   # Google Cloud Console
   # 1. Navigate to APIs & Credentials
   # 2. Create new OAuth 2.0 Client ID
   # 3. Configure redirect URI: com.freightagent.app:/oauth2redirect
   # 4. Note new client ID
   ```

2. **Update Application Configuration**
   ```kotlin
   // Update CLIENT_ID in AuthorizationRequest
   const val CLIENT_ID = "new-client-id-here"
   ```

3. **Deploy Updated Application**
   ```bash
   # Update app configuration
   # Build and deploy new version
   ./gradlew assembleRelease
   ```

4. **Revoke Old Client Credentials**
   ```bash
   # After deployment verification
   # Delete old OAuth client in Google Cloud Console
   ```

#### 2. Access Token Rotation

**Frequency**: Automatic (based on token expiration)

```kotlin
// Automatic token refresh implementation
class TokenRefreshManager @Inject constructor(
    private val secureTokenStorage: SecureTokenStorage,
    private val tokenService: TokenService
) {
    
    suspend fun refreshAccessToken(): Result<TokenResponse> {
        val refreshToken = secureTokenStorage.getRefreshToken()
            ?: return Result.failure(Exception("No refresh token available"))
        
        return try {
            val request = RefreshTokenRequest(
                grant_type = "refresh_token",
                refresh_token = refreshToken,
                client_id = AuthorizationRequest.CLIENT_ID
            )
            
            val newTokens = tokenService.refreshToken(request)
            secureTokenStorage.storeTokens(newTokens)
            
            Log.i(TAG, "Access token refreshed successfully")
            Result.success(newTokens)
        } catch (e: Exception) {
            Log.e(TAG, "Token refresh failed", e)
            // Clear tokens and force re-authentication
            secureTokenStorage.clearTokens()
            Result.failure(e)
        }
    }
}
```

#### 3. Emergency Token Revocation

**Trigger Conditions**:
- Security breach detected
- Device reported lost/stolen
- Suspicious activity detected
- User requests account deactivation

```kotlin
// Emergency token revocation
class EmergencyTokenRevocation @Inject constructor(
    private val secureTokenStorage: SecureTokenStorage,
    private val backendAuthService: BackendAuthService
) {
    
    suspend fun revokeAllTokens(reason: RevocationReason): Result<Unit> {
        return try {
            val accessToken = secureTokenStorage.getAccessToken()
            val refreshToken = secureTokenStorage.getRefreshToken()
            
            // Revoke tokens on server side
            if (accessToken != null || refreshToken != null) {
                val request = RevokeRequest(
                    access_token = accessToken,
                    refresh_token = refreshToken,
                    reason = reason.name
                )
                
                backendAuthService.revokeAllTokens(request)
            }
            
            // Clear local tokens
            secureTokenStorage.clearTokens()
            
            // Log security event
            logSecurityEvent("TOKEN_REVOCATION", mapOf(
                "reason" to reason.name,
                "timestamp" to System.currentTimeMillis()
            ))
            
            Result.success(Unit)
        } catch (e: Exception) {
            Log.e(TAG, "Token revocation failed", e)
            // Still clear local tokens even if server revocation fails
            secureTokenStorage.clearTokens()
            Result.failure(e)
        }
    }
}

enum class RevocationReason {
    SECURITY_BREACH,
    DEVICE_LOST,
    SUSPICIOUS_ACTIVITY,
    USER_REQUEST,
    POLICY_VIOLATION
}
```

### Monitoring and Alerting

```kotlin
// Security monitoring and alerting
class SecurityMonitor @Inject constructor(
    private val telemetryManager: TelemetryManager
) {
    
    fun monitorAuthenticationEvents() {
        // Monitor failed authentication attempts
        // Track token refresh failures
        // Alert on suspicious patterns
    }
    
    fun logSecurityEvent(eventType: String, details: Map<String, Any>) {
        val event = TelemetryEvent(
            event_name = "security_event_$eventType",
            properties = details + mapOf(
                "app_version" to BuildConfig.VERSION_NAME,
                "device_model" to Build.MODEL,
                "security_patch" to Build.VERSION.SECURITY_PATCH
            ),
            pii_classification = PIIClassification.INTERNAL_ONLY
        )
        
        telemetryManager.logEvent(event)
    }
}
```

## Security Testing and Validation

### Authentication Flow Testing

```kotlin
// Unit tests for authentication flow
@RunWith(JUnit4::class)
class AuthenticationFlowTest {
    
    @Test
    fun `PKCE code verifier generates secure random values`() {
        val generator = PKCEGenerator()
        val codeVerifier1 = generator.generateCodeVerifier()
        val codeVerifier2 = generator.generateCodeVerifier()
        
        // Verify uniqueness
        assertNotEquals(codeVerifier1, codeVerifier2)
        
        // Verify length (43-128 characters for URL-safe base64)
        assertTrue(codeVerifier1.length in 43..128)
        assertTrue(codeVerifier2.length in 43..128)
    }
    
    @Test
    fun `Code challenge correctly implements S256`() {
        val generator = PKCEGenerator()
        val codeVerifier = "test-verifier"
        val codeChallenge = generator.generateCodeChallenge(codeVerifier)
        
        // Manually verify SHA256 + Base64URL encoding
        val digest = MessageDigest.getInstance("SHA-256")
        val expected = Base64.encodeToString(
            digest.digest(codeVerifier.toByteArray(Charsets.UTF_8)),
            Base64.URL_SAFE or Base64.NO_WRAP or Base64.NO_PADDING
        )
        
        assertEquals(expected, codeChallenge)
    }
}
```

### Token Storage Security Tests

```kotlin
@RunWith(AndroidJUnit4::class)
class SecureTokenStorageTest {
    
    @Test
    fun `Tokens stored in encrypted preferences are not readable in plain text`() {
        val storage = SecureTokenStorage(ApplicationProvider.getApplicationContext())
        val testTokens = TokenResponse(
            access_token = "test-access-token",
            refresh_token = "test-refresh-token",
            id_token = null,
            token_type = "Bearer",
            expires_in = 3600,
            scope = "openid profile email"
        )
        
        storage.storeTokens(testTokens)
        
        // Verify tokens are stored
        assertEquals("test-access-token", storage.getAccessToken())
        assertEquals("test-refresh-token", storage.getRefreshToken())
        
        // Verify tokens are encrypted in storage
        val prefs = ApplicationProvider.getApplicationContext()
            .getSharedPreferences("secure_tokens", Context.MODE_PRIVATE)
        val rawValue = prefs.getString("access_token", null)
        
        // Raw value should be encrypted, not plain text
        assertNotEquals("test-access-token", rawValue)
        assertTrue(rawValue?.contains("test-access-token") == false)
    }
}
```

## Compliance and Audit Requirements

### Security Audit Checklist

- [ ] **OAuth2 PKCE Implementation**: RFC 8252 compliance verified
- [ ] **No Embedded Secrets**: APK analysis confirms no hardcoded credentials
- [ ] **Secure Token Storage**: Android Keystore + EncryptedSharedPreferences
- [ ] **PII Redaction**: All logging redacts sensitive information
- [ ] **Token Rotation**: Automated refresh and manual revocation procedures
- [ ] **Security Monitoring**: Failed attempts and suspicious activity tracking
- [ ] **Penetration Testing**: Third-party security assessment completed
- [ ] **Code Review**: Security-focused code review process implemented

### Privacy Impact Assessment

1. **Data Collection Scope**: Limited to OpenID Connect profile data
2. **Storage Duration**: Tokens expire per OAuth2 specification
3. **Third-Party Sharing**: Server-side token exchange only for authorized services
4. **User Control**: Token revocation and account deletion capabilities
5. **Audit Trail**: Security events logged for compliance monitoring

---

*Security Specification v1.0 - Created 2025-09-14*
*Classification: Internal Use - Security Sensitive*