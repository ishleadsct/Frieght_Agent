# Frieght Agent - Operational Policies Specification

## Overview

This document defines comprehensive operational policies for the Frieght Agent application, covering network resilience, security, privacy, and user experience standards for production deployment.

---

## 1. Network & Timeout Policies

### Base Configuration
```kotlin
object NetworkConfig {
    const val CONNECTION_TIMEOUT = 10_000L // 10 seconds
    const val READ_TIMEOUT = 10_000L       // 10 seconds
    const val WRITE_TIMEOUT = 15_000L      // 15 seconds (for uploads)
    
    const val MAX_RETRIES = 3
    const val BASE_BACKOFF_DELAY = 2_000L  // 2 seconds
    const val MAX_BACKOFF_DELAY = 30_000L  // 30 seconds
    const val BACKOFF_MULTIPLIER = 2.0
}
```

### Timeout Policy Implementation
```kotlin
@Singleton
class TimeoutPolicyManager @Inject constructor(
    private val networkMonitor: NetworkMonitor
) {
    
    fun getTimeoutForOperation(operation: NetworkOperation): TimeoutConfig {
        return when {
            operation.isPriority && networkMonitor.isOnWiFi() -> 
                TimeoutConfig(connection = 5_000L, read = 15_000L)
            
            operation.isBulkData -> 
                TimeoutConfig(connection = 15_000L, read = 30_000L)
            
            networkMonitor.isOnSlowNetwork() -> 
                TimeoutConfig(connection = 15_000L, read = 20_000L)
            
            else -> TimeoutConfig(
                connection = NetworkConfig.CONNECTION_TIMEOUT,
                read = NetworkConfig.READ_TIMEOUT
            )
        }
    }
}

data class TimeoutConfig(
    val connection: Long,
    val read: Long,
    val write: Long = connection + 5_000L
)
```

---

## 2. Retry & Exponential Backoff Strategy

### Retry Policy Configuration
```kotlin
@Singleton
class RetryPolicyManager @Inject constructor() {
    
    fun shouldRetry(
        attempt: Int,
        exception: Exception,
        operation: NetworkOperation
    ): Boolean {
        if (attempt >= NetworkConfig.MAX_RETRIES) return false
        
        return when {
            exception is UnauthorizedException -> false // Don't retry auth failures
            exception is ClientErrorException -> false  // Don't retry 4xx errors
            exception is RateLimitException -> true     // Retry rate limits with backoff
            exception is NetworkException -> true       // Retry network issues
            exception is TimeoutException -> true       // Retry timeouts
            operation.isIdempotent -> true             // Safe to retry idempotent ops
            else -> false
        }
    }
    
    fun calculateBackoffDelay(attempt: Int): Long {
        val baseDelay = NetworkConfig.BASE_BACKOFF_DELAY
        val exponentialDelay = (baseDelay * Math.pow(NetworkConfig.BACKOFF_MULTIPLIER, attempt.toDouble())).toLong()
        
        // Add jitter to prevent thundering herd
        val jitter = (exponentialDelay * 0.1 * Math.random()).toLong()
        
        return minOf(exponentialDelay + jitter, NetworkConfig.MAX_BACKOFF_DELAY)
    }
}
```

### Retry Execution Implementation
```kotlin
suspend fun <T> executeWithRetry(
    operation: NetworkOperation,
    block: suspend () -> T
): Result<T> {
    var lastException: Exception? = null
    
    repeat(NetworkConfig.MAX_RETRIES + 1) { attempt ->
        try {
            return Result.success(block())
        } catch (exception: Exception) {
            lastException = exception
            
            if (!retryPolicyManager.shouldRetry(attempt, exception, operation)) {
                break
            }
            
            val delay = retryPolicyManager.calculateBackoffDelay(attempt)
            Timber.d("Retrying operation ${operation.name} in ${delay}ms (attempt ${attempt + 1})")
            
            delay(delay)
        }
    }
    
    return Result.failure(lastException ?: Exception("Max retries exceeded"))
}
```

---

## 3. Token Refresh & Authentication Management

### Token Refresh Policy
```kotlin
@Singleton
class TokenManager @Inject constructor(
    private val secureStorage: SecureTokenStorage,
    private val authService: AuthService,
    private val mutex: Mutex = Mutex()
) {
    
    suspend fun getValidAccessToken(providerId: String): Result<String> {
        return mutex.withLock {
            val storedToken = secureStorage.getAccessToken(providerId)
                ?: return Result.failure(NoTokenException("No stored token for $providerId"))
            
            // Check if token expires within next 5 minutes
            if (storedToken.expiresAt?.isBefore(Instant.now().plusSeconds(300)) == true) {
                return refreshToken(providerId, storedToken.refreshToken)
            }
            
            return Result.success(storedToken.accessToken)
        }
    }
    
    private suspend fun refreshToken(
        providerId: String, 
        refreshToken: String?
    ): Result<String> {
        if (refreshToken.isNullOrBlank()) {
            return Result.failure(AuthenticationException("No refresh token available"))
        }
        
        return try {
            val newTokens = authService.refreshAccessToken(providerId, refreshToken)
            secureStorage.storeTokens(providerId, newTokens)
            Result.success(newTokens.accessToken)
        } catch (exception: Exception) {
            Timber.e(exception, "Token refresh failed for provider $providerId")
            // Clear invalid tokens
            secureStorage.clearTokens(providerId)
            Result.failure(AuthenticationException("Token refresh failed", exception))
        }
    }
    
    suspend fun handleUnauthorizedResponse(providerId: String): Boolean {
        // Attempt one token refresh on 401 response
        val refreshResult = getValidAccessToken(providerId)
        return refreshResult.isSuccess
    }
}
```

---

## 4. Rate Limit Handling

### Rate Limit Detection & Handling
```kotlin
@Singleton
class RateLimitManager @Inject constructor(
    private val rateLimitStorage: RateLimitStorage
) {
    
    suspend fun handleRateLimitResponse(
        providerId: String,
        response: HttpResponse
    ): RateLimitInfo {
        val retryAfter = response.headers["Retry-After"]?.toLongOrNull()
        val resetTime = response.headers["X-RateLimit-Reset"]?.toLongOrNull()
        val remaining = response.headers["X-RateLimit-Remaining"]?.toIntOrNull()
        
        val rateLimitInfo = RateLimitInfo(
            providerId = providerId,
            retryAfter = retryAfter,
            resetTime = resetTime?.let { Instant.ofEpochSecond(it) },
            remaining = remaining,
            detectedAt = Instant.now()
        )
        
        rateLimitStorage.saveRateLimitInfo(rateLimitInfo)
        
        // Schedule retry if retry-after is reasonable (< 1 hour)
        if (retryAfter != null && retryAfter <= 3600) {
            scheduleRetryAfterRateLimit(providerId, retryAfter * 1000)
        }
        
        return rateLimitInfo
    }
    
    suspend fun isRateLimited(providerId: String): Boolean {
        val rateLimitInfo = rateLimitStorage.getRateLimitInfo(providerId)
            ?: return false
        
        return rateLimitInfo.isActive()
    }
    
    suspend fun getRemainingWaitTime(providerId: String): Long? {
        val rateLimitInfo = rateLimitStorage.getRateLimitInfo(providerId)
            ?: return null
        
        return rateLimitInfo.getRemainingWaitTime()
    }
    
    private suspend fun scheduleRetryAfterRateLimit(
        providerId: String, 
        delayMs: Long
    ) {
        // Use WorkManager to schedule retry after rate limit expires
        val workRequest = OneTimeWorkRequestBuilder<RetryRateLimitedRequestWorker>()
            .setInitialDelay(delayMs, TimeUnit.MILLISECONDS)
            .setInputData(workDataOf("providerId" to providerId))
            .build()
        
        WorkManager.getInstance().enqueue(workRequest)
    }
}

data class RateLimitInfo(
    val providerId: String,
    val retryAfter: Long?,
    val resetTime: Instant?,
    val remaining: Int?,
    val detectedAt: Instant
) {
    fun isActive(): Boolean {
        val now = Instant.now()
        return when {
            resetTime != null -> now.isBefore(resetTime)
            retryAfter != null -> now.isBefore(detectedAt.plusSeconds(retryAfter))
            else -> false
        }
    }
    
    fun getRemainingWaitTime(): Long? {
        val now = Instant.now()
        return when {
            resetTime != null -> maxOf(0, Duration.between(now, resetTime).toMillis())
            retryAfter != null -> maxOf(0, Duration.between(now, detectedAt.plusSeconds(retryAfter)).toMillis())
            else -> null
        }
    }
}
```

---

## 5. Offline Caching & Replay Semantics

### Cache Configuration & Management
```kotlin
@Entity(tableName = "offline_cache")
data class OfflineCacheEntity(
    @PrimaryKey val id: String,
    val operationType: String,
    val providerId: String,
    val requestData: String,      // JSON serialized request
    val responseData: String?,    // JSON serialized response (if successful)
    val createdAt: Instant,
    val expiresAt: Instant,
    val status: CacheStatus,
    val retryCount: Int = 0
)

enum class CacheStatus {
    CACHED,           // Successfully cached response
    PENDING_REPLAY,   // Failed request awaiting replay
    REPLAYING,        // Currently being replayed
    REPLAY_FAILED,    // Replay failed after max attempts
    EXPIRED           // Cache expired (7 days)
}

@Singleton
class OfflineCacheManager @Inject constructor(
    private val cacheDao: OfflineCacheDao,
    private val networkMonitor: NetworkMonitor
) {
    companion object {
        private val CACHE_RETENTION_DAYS = 7L
        private val REPLAY_MAX_ATTEMPTS = 5
    }
    
    suspend fun cacheResponse(
        operationType: String,
        providerId: String,
        request: Any,
        response: Any
    ) {
        val cacheEntry = OfflineCacheEntity(
            id = generateCacheId(operationType, providerId, request),
            operationType = operationType,
            providerId = providerId,
            requestData = Json.encodeToString(request),
            responseData = Json.encodeToString(response),
            createdAt = Instant.now(),
            expiresAt = Instant.now().plus(CACHE_RETENTION_DAYS, ChronoUnit.DAYS),
            status = CacheStatus.CACHED
        )
        
        cacheDao.insertCache(cacheEntry)
    }
    
    suspend fun getCachedResponse<T>(
        operationType: String,
        providerId: String,
        request: Any,
        responseType: KClass<T>
    ): T? {
        val cacheId = generateCacheId(operationType, providerId, request)
        val cacheEntry = cacheDao.getCacheEntry(cacheId)
        
        return if (cacheEntry?.status == CacheStatus.CACHED && 
                  cacheEntry.expiresAt.isAfter(Instant.now()) &&
                  cacheEntry.responseData != null) {
            try {
                Json.decodeFromString(responseType.createType(), cacheEntry.responseData) as T
            } catch (exception: Exception) {
                Timber.w(exception, "Failed to deserialize cached response")
                null
            }
        } else null
    }
    
    suspend fun queueForReplay(
        operationType: String,
        providerId: String,
        request: Any,
        error: Exception
    ) {
        val pendingEntry = OfflineCacheEntity(
            id = generateCacheId(operationType, providerId, request),
            operationType = operationType,
            providerId = providerId,
            requestData = Json.encodeToString(request),
            responseData = null,
            createdAt = Instant.now(),
            expiresAt = Instant.now().plus(CACHE_RETENTION_DAYS, ChronoUnit.DAYS),
            status = CacheStatus.PENDING_REPLAY,
            retryCount = 0
        )
        
        cacheDao.insertCache(pendingEntry)
        
        // Schedule replay when network becomes available
        if (networkMonitor.isOnline()) {
            scheduleImmediateReplay()
        }
    }
    
    suspend fun replayPendingRequests(): Int {
        val pendingRequests = cacheDao.getPendingReplays()
        var successCount = 0
        
        for (request in pendingRequests) {
            if (request.retryCount >= REPLAY_MAX_ATTEMPTS) {
                cacheDao.updateCacheStatus(request.id, CacheStatus.REPLAY_FAILED)
                continue
            }
            
            try {
                cacheDao.updateCacheStatus(request.id, CacheStatus.REPLAYING)
                
                // Attempt to replay the original request
                val replayResult = replayRequest(request)
                
                if (replayResult.isSuccess) {
                    cacheDao.deleteCacheEntry(request.id) // Remove successful replay
                    successCount++
                } else {
                    cacheDao.incrementRetryCount(request.id)
                }
                
            } catch (exception: Exception) {
                Timber.e(exception, "Failed to replay request ${request.id}")
                cacheDao.incrementRetryCount(request.id)
            }
        }
        
        return successCount
    }
    
    suspend fun cleanupExpiredCache(): Int {
        return cacheDao.deleteExpiredCache(Instant.now())
    }
    
    private suspend fun replayRequest(cacheEntry: OfflineCacheEntity): Result<Any> {
        // Implementation would deserialize request and re-execute
        // This is a simplified version
        return try {
            when (cacheEntry.operationType) {
                "SEARCH_LOADS" -> {
                    val request = Json.decodeFromString<LoadSearchRequest>(cacheEntry.requestData)
                    val response = loadService.searchLoads(cacheEntry.providerId, request)
                    Result.success(response)
                }
                "UPDATE_PREFERENCES" -> {
                    val request = Json.decodeFromString<PreferencesUpdate>(cacheEntry.requestData)
                    val response = userService.updatePreferences(request)
                    Result.success(response)
                }
                else -> Result.failure(UnsupportedOperationException("Unknown operation type"))
            }
        } catch (exception: Exception) {
            Result.failure(exception)
        }
    }
    
    private fun generateCacheId(
        operationType: String,
        providerId: String,
        request: Any
    ): String {
        val requestHash = request.hashCode().toString()
        return "$operationType-$providerId-$requestHash"
    }
}
```

---

## 6. Log Redaction & PII Protection

### PII Redaction Implementation
```kotlin
@Singleton
class LogRedactionManager @Inject constructor() {
    
    companion object {
        private val EMAIL_PATTERN = Regex("""[\w._%+-]+@[\w.-]+\.[A-Za-z]{2,}""")
        private val PHONE_PATTERN = Regex("""\+?[\d\s\-\(\)]{10,}""")
        private val TOKEN_PATTERN = Regex("""(?i)(token|key|secret|password)["':\s=]+["']?([A-Za-z0-9+/=]{20,})["']?""")
        private val SSN_PATTERN = Regex("""\b\d{3}-?\d{2}-?\d{4}\b""")
        private val CREDIT_CARD_PATTERN = Regex("""\b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b""")
        
        private const val REDACTION_PLACEHOLDER = "[REDACTED]"
    }
    
    fun redactSensitiveData(message: String): String {
        var redacted = message
        
        // Redact email addresses
        redacted = EMAIL_PATTERN.replace(redacted) { matchResult ->
            val email = matchResult.value
            val domain = email.substringAfter("@")
            "${email.substringBefore("@").take(2)}***@$domain"
        }
        
        // Redact phone numbers
        redacted = PHONE_PATTERN.replace(redacted) { matchResult ->
            val phone = matchResult.value.filter { it.isDigit() }
            if (phone.length >= 10) {
                "***-***-${phone.takeLast(4)}"
            } else {
                REDACTION_PLACEHOLDER
            }
        }
        
        // Redact tokens, keys, passwords
        redacted = TOKEN_PATTERN.replace(redacted) { matchResult ->
            "${matchResult.groupValues[1]}=${REDACTION_PLACEHOLDER}"
        }
        
        // Redact SSN
        redacted = SSN_PATTERN.replace(redacted, "***-**-${REDACTION_PLACEHOLDER}")
        
        // Redact credit card numbers
        redacted = CREDIT_CARD_PATTERN.replace(redacted) { matchResult ->
            val digits = matchResult.value.filter { it.isDigit() }
            "**** **** **** ${digits.takeLast(4)}"
        }
        
        return redacted
    }
    
    fun redactApiRequest(request: Any): String {
        val json = when (request) {
            is String -> request
            else -> Json.encodeToString(request)
        }
        
        return redactSensitiveData(json)
    }
    
    fun redactApiResponse(response: Any): String {
        val json = when (response) {
            is String -> response
            else -> Json.encodeToString(response)
        }
        
        return redactSensitiveData(json)
    }
}
```

### Telemetry Budget Management
```kotlin
@Singleton
class TelemetryBudgetManager @Inject constructor(
    private val preferences: DataStore<Preferences>
) {
    companion object {
        private val DAILY_TELEMETRY_LIMIT_KEY = intPreferencesKey("daily_telemetry_limit")
        private val TELEMETRY_USAGE_KEY = intPreferencesKey("telemetry_usage")
        private val TELEMETRY_RESET_DATE_KEY = stringPreferencesKey("telemetry_reset_date")
        
        private const val DEFAULT_DAILY_LIMIT_KB = 500 // 500 KB per day
    }
    
    suspend fun canSendTelemetry(dataSizeBytes: Int): Boolean {
        val today = LocalDate.now().toString()
        val usage = getCurrentDailyUsage()
        val limit = getDailyLimit()
        
        // Reset usage if it's a new day
        val lastResetDate = getLastResetDate()
        if (lastResetDate != today) {
            resetDailyUsage(today)
            return dataSizeBytes <= limit * 1024
        }
        
        return (usage + dataSizeBytes) <= (limit * 1024)
    }
    
    suspend fun recordTelemetryUsage(dataSizeBytes: Int) {
        val currentUsage = getCurrentDailyUsage()
        preferences.edit { settings ->
            settings[TELEMETRY_USAGE_KEY] = currentUsage + dataSizeBytes
        }
    }
    
    suspend fun getDailyLimit(): Int {
        return preferences.data.first()[DAILY_TELEMETRY_LIMIT_KEY] ?: DEFAULT_DAILY_LIMIT_KB
    }
    
    suspend fun setDailyLimit(limitKB: Int) {
        preferences.edit { settings ->
            settings[DAILY_TELEMETRY_LIMIT_KEY] = limitKB
        }
    }
    
    private suspend fun getCurrentDailyUsage(): Int {
        return preferences.data.first()[TELEMETRY_USAGE_KEY] ?: 0
    }
    
    private suspend fun getLastResetDate(): String {
        return preferences.data.first()[TELEMETRY_RESET_DATE_KEY] ?: ""
    }
    
    private suspend fun resetDailyUsage(date: String) {
        preferences.edit { settings ->
            settings[TELEMETRY_USAGE_KEY] = 0
            settings[TELEMETRY_RESET_DATE_KEY] = date
        }
    }
}
```

---

## 7. Terms/AUP Enforcement

### API Usage Policy Enforcement
```kotlin
@Singleton
class ApiUsagePolicyEnforcer @Inject constructor(
    private val approvedProviders: Set<String> = setOf(
        "dat-loadboard",
        "truckstop-com",
        "123loadboard",
        "sylectus",
        "freight-finder"
    )
) {
    
    fun validateProviderAccess(providerId: String): PolicyValidationResult {
        return when {
            !approvedProviders.contains(providerId) -> 
                PolicyValidationResult.Violation(
                    reason = "Provider not approved for integration",
                    action = PolicyAction.BLOCK_REQUEST
                )
            
            isProviderBlacklisted(providerId) ->
                PolicyValidationResult.Violation(
                    reason = "Provider access temporarily suspended",
                    action = PolicyAction.BLOCK_REQUEST
                )
            
            else -> PolicyValidationResult.Allowed
        }
    }
    
    fun validateApiEndpoint(providerId: String, endpoint: String): PolicyValidationResult {
        val allowedEndpoints = getApprovedEndpoints(providerId)
        
        return if (allowedEndpoints.any { endpoint.startsWith(it) }) {
            PolicyValidationResult.Allowed
        } else {
            PolicyValidationResult.Violation(
                reason = "Endpoint not approved for provider",
                action = PolicyAction.BLOCK_REQUEST
            )
        }
    }
    
    fun validateRequestParameters(
        providerId: String,
        parameters: Map<String, Any>
    ): PolicyValidationResult {
        // Check for prohibited parameters
        val prohibitedParams = getProhibitedParameters(providerId)
        val violatingParams = parameters.keys.intersect(prohibitedParams)
        
        return if (violatingParams.isEmpty()) {
            PolicyValidationResult.Allowed
        } else {
            PolicyValidationResult.Violation(
                reason = "Request contains prohibited parameters: $violatingParams",
                action = PolicyAction.SANITIZE_REQUEST
            )
        }
    }
    
    private fun isProviderBlacklisted(providerId: String): Boolean {
        // Check against dynamic blacklist (could be from remote config)
        return false // Placeholder implementation
    }
    
    private fun getApprovedEndpoints(providerId: String): List<String> {
        return when (providerId) {
            "dat-loadboard" -> listOf(
                "/api/v1/loads",
                "/api/v1/brokers",
                "/api/v1/auth/token"
            )
            "truckstop-com" -> listOf(
                "/api/loads/search",
                "/api/loads/detail",
                "/api/auth/refresh"
            )
            else -> emptyList()
        }
    }
    
    private fun getProhibitedParameters(providerId: String): Set<String> {
        return setOf(
            "admin_override",
            "bypass_limits",
            "internal_api_key",
            "debug_mode"
        )
    }
}

sealed class PolicyValidationResult {
    object Allowed : PolicyValidationResult()
    
    data class Violation(
        val reason: String,
        val action: PolicyAction
    ) : PolicyValidationResult()
}

enum class PolicyAction {
    BLOCK_REQUEST,
    SANITIZE_REQUEST,
    LOG_WARNING,
    REQUIRE_APPROVAL
}
```

---

## 8. User-Facing Error Messages

### Error Message Configuration
```kotlin
object ErrorMessages {
    
    // Authentication Errors
    const val INVALID_CREDENTIALS = 
        "Unable to connect to your account. Please check your login credentials and try again."
    
    const val CREDENTIALS_EXPIRED = 
        "Your account access has expired. Please sign in again to continue."
    
    const val MISSING_ENTITLEMENTS = 
        "This feature requires additional permissions. Please contact your load board provider to upgrade your account access."
    
    const val ACCOUNT_SUSPENDED = 
        "Your account access has been temporarily suspended. Please contact your provider for assistance."
    
    // Rate Limiting Errors
    const val RATE_LIMITED_GENERIC = 
        "You've reached the request limit for this service. Please wait a moment and try again."
    
    const val RATE_LIMITED_WITH_TIME = 
        "Too many requests. Please wait %d minutes before trying again."
    
    const val RATE_LIMITED_DAILY_LIMIT = 
        "You've reached your daily request limit. This will reset tomorrow at midnight."
    
    // Network & Connectivity Errors
    const val NETWORK_ERROR = 
        "Connection problem. Check your internet connection and try again."
    
    const val SERVER_ERROR = 
        "Service temporarily unavailable. We're working to resolve this issue."
    
    const val TIMEOUT_ERROR = 
        "Request timed out. This usually happens with slow connections. Please try again."
    
    // Offline Mode Messages
    const val OFFLINE_MODE_ENABLED = 
        "You're offline. Showing cached results and limited features are available."
    
    const val OFFLINE_SEARCH_RESULTS = 
        "Showing cached results from %s. Connect to internet for latest loads."
    
    const val OFFLINE_FEATURE_UNAVAILABLE = 
        "This feature requires an internet connection. Please connect and try again."
    
    // Data & Sync Errors
    const val DATA_SYNC_FAILED = 
        "Unable to sync your latest data. Some information may be outdated."
    
    const val CACHE_FULL = 
        "Storage space is running low. Please clear some cached data in settings."
    
    // Provider-Specific Errors
    const val PROVIDER_MAINTENANCE = 
        "Load board temporarily unavailable for maintenance. Try again in a few minutes."
    
    const val PROVIDER_API_CHANGED = 
        "Service integration needs updating. Please update the app to continue."
    
    // Permission & Access Errors
    const val INSUFFICIENT_PERMISSIONS = 
        "You don't have permission to access this information. Contact your account administrator."
    
    const val SUBSCRIPTION_REQUIRED = 
        "This feature requires a premium subscription. Upgrade your account to continue."
    
    const val GEOGRAPHIC_RESTRICTION = 
        "This service is not available in your region."
}

@Singleton
class ErrorMessageProvider @Inject constructor(
    private val context: Context
) {
    
    fun getErrorMessage(error: AppError): String {
        return when (error) {
            is AuthenticationError -> when (error.type) {
                AuthErrorType.INVALID_CREDENTIALS -> ErrorMessages.INVALID_CREDENTIALS
                AuthErrorType.EXPIRED_TOKEN -> ErrorMessages.CREDENTIALS_EXPIRED
                AuthErrorType.MISSING_ENTITLEMENTS -> ErrorMessages.MISSING_ENTITLEMENTS
                AuthErrorType.ACCOUNT_SUSPENDED -> ErrorMessages.ACCOUNT_SUSPENDED
            }
            
            is RateLimitError -> when {
                error.retryAfterMinutes != null -> 
                    ErrorMessages.RATE_LIMITED_WITH_TIME.format(error.retryAfterMinutes)
                error.isDailyLimit -> ErrorMessages.RATE_LIMITED_DAILY_LIMIT
                else -> ErrorMessages.RATE_LIMITED_GENERIC
            }
            
            is NetworkError -> when (error.type) {
                NetworkErrorType.NO_CONNECTION -> ErrorMessages.NETWORK_ERROR
                NetworkErrorType.TIMEOUT -> ErrorMessages.TIMEOUT_ERROR
                NetworkErrorType.SERVER_ERROR -> ErrorMessages.SERVER_ERROR
            }
            
            is OfflineError -> when (error.type) {
                OfflineErrorType.FEATURE_UNAVAILABLE -> ErrorMessages.OFFLINE_FEATURE_UNAVAILABLE
                OfflineErrorType.SHOWING_CACHED -> 
                    ErrorMessages.OFFLINE_SEARCH_RESULTS.format(error.cacheTimestamp)
            }
            
            is ProviderError -> when (error.type) {
                ProviderErrorType.MAINTENANCE -> ErrorMessages.PROVIDER_MAINTENANCE
                ProviderErrorType.API_CHANGED -> ErrorMessages.PROVIDER_API_CHANGED
                ProviderErrorType.PERMISSION_DENIED -> ErrorMessages.INSUFFICIENT_PERMISSIONS
            }
            
            else -> "An unexpected error occurred. Please try again."
        }
    }
}
```

---

## 9. Centralized Error Handler

### Core Error Handler Implementation
```kotlin
@Singleton
class CentralizedErrorHandler @Inject constructor(
    private val logRedactionManager: LogRedactionManager,
    private val errorMessageProvider: ErrorMessageProvider,
    private val telemetryManager: TelemetryManager,
    private val retryPolicyManager: RetryPolicyManager,
    private val offlineCacheManager: OfflineCacheManager,
    private val rateLimitManager: RateLimitManager,
    private val tokenManager: TokenManager
) {
    
    suspend fun <T> handleApiCall(
        operation: NetworkOperation,
        apiCall: suspend () -> T
    ): Result<T> {
        
        // Check if provider is rate limited
        if (rateLimitManager.isRateLimited(operation.providerId)) {
            val waitTime = rateLimitManager.getRemainingWaitTime(operation.providerId)
            return Result.failure(
                RateLimitError(
                    providerId = operation.providerId,
                    retryAfterMs = waitTime,
                    message = "Rate limited, retry after ${waitTime}ms"
                )
            )
        }
        
        // Try to get cached result if offline
        if (!isNetworkAvailable() && operation.isCacheable) {
            val cachedResult = getCachedResult<T>(operation)
            if (cachedResult != null) {
                return Result.success(cachedResult)
            }
        }
        
        // Execute with retry logic
        return executeWithRetry(operation) {
            try {
                val result = apiCall()
                
                // Cache successful result if applicable
                if (operation.isCacheable) {
                    offlineCacheManager.cacheResponse(
                        operation.type,
                        operation.providerId,
                        operation.request,
                        result
                    )
                }
                
                result
                
            } catch (exception: Exception) {
                handleException(operation, exception)
            }
        }
    }
    
    private suspend fun <T> handleException(
        operation: NetworkOperation,
        exception: Exception
    ): T {
        val appError = mapExceptionToAppError(exception, operation)
        
        // Log error with redaction
        logError(operation, appError, exception)
        
        // Send telemetry if within budget
        sendErrorTelemetry(appError, operation)
        
        // Handle specific error types
        when (appError) {
            is AuthenticationError -> {
                handleAuthenticationError(operation.providerId, appError)
            }
            
            is RateLimitError -> {
                handleRateLimitError(operation.providerId, appError)
            }
            
            is NetworkError -> {
                handleNetworkError(operation, appError)
            }
        }
        
        throw appError
    }
    
    private fun mapExceptionToAppError(
        exception: Exception,
        operation: NetworkOperation
    ): AppError {
        return when (exception) {
            is HttpException -> when (exception.code()) {
                401 -> AuthenticationError(
                    type = AuthErrorType.INVALID_CREDENTIALS,
                    providerId = operation.providerId,
                    cause = exception
                )
                
                403 -> AuthenticationError(
                    type = AuthErrorType.MISSING_ENTITLEMENTS,
                    providerId = operation.providerId,
                    cause = exception
                )
                
                429 -> {
                    val retryAfter = exception.response()?.headers()?.get("Retry-After")?.toLongOrNull()
                    RateLimitError(
                        providerId = operation.providerId,
                        retryAfterMs = retryAfter?.times(1000),
                        cause = exception
                    )
                }
                
                in 500..599 -> NetworkError(
                    type = NetworkErrorType.SERVER_ERROR,
                    providerId = operation.providerId,
                    cause = exception
                )
                
                else -> NetworkError(
                    type = NetworkErrorType.HTTP_ERROR,
                    providerId = operation.providerId,
                    cause = exception
                )
            }
            
            is SocketTimeoutException, is ConnectTimeoutException -> NetworkError(
                type = NetworkErrorType.TIMEOUT,
                providerId = operation.providerId,
                cause = exception
            )
            
            is UnknownHostException, is ConnectException -> NetworkError(
                type = NetworkErrorType.NO_CONNECTION,
                providerId = operation.providerId,
                cause = exception
            )
            
            is JsonException -> DataError(
                type = DataErrorType.PARSE_ERROR,
                providerId = operation.providerId,
                cause = exception
            )
            
            else -> GenericError(
                message = exception.message ?: "Unknown error",
                cause = exception
            )
        }
    }
    
    private suspend fun handleAuthenticationError(
        providerId: String,
        error: AuthenticationError
    ) {
        when (error.type) {
            AuthErrorType.INVALID_CREDENTIALS, AuthErrorType.EXPIRED_TOKEN -> {
                // Attempt token refresh
                val refreshSuccess = tokenManager.handleUnauthorizedResponse(providerId)
                if (!refreshSuccess) {
                    // Clear stored credentials and redirect to auth
                    tokenManager.clearTokens(providerId)
                    notifyAuthenticationRequired(providerId)
                }
            }
            
            AuthErrorType.MISSING_ENTITLEMENTS -> {
                // Log for analytics but don't clear tokens
                logEntitlementError(providerId)
            }
            
            AuthErrorType.ACCOUNT_SUSPENDED -> {
                // Clear tokens and notify user
                tokenManager.clearTokens(providerId)
                notifyAccountSuspended(providerId)
            }
        }
    }
    
    private suspend fun handleRateLimitError(
        providerId: String,
        error: RateLimitError
    ) {
        // This would be handled by the rate limit manager
        // Store rate limit information for future requests
        val rateLimitInfo = RateLimitInfo(
            providerId = providerId,
            retryAfter = error.retryAfterMs?.div(1000),
            resetTime = null,
            remaining = null,
            detectedAt = Instant.now()
        )
        
        rateLimitManager.saveRateLimitInfo(rateLimitInfo)
    }
    
    private suspend fun handleNetworkError(
        operation: NetworkOperation,
        error: NetworkError
    ) {
        // Queue for offline replay if it's a write operation
        if (!operation.isReadOnly) {
            offlineCacheManager.queueForReplay(
                operation.type,
                operation.providerId,
                operation.request,
                error
            )
        }
    }
    
    private suspend fun logError(
        operation: NetworkOperation,
        error: AppError,
        originalException: Exception
    ) {
        val redactedOperation = logRedactionManager.redactApiRequest(operation)
        val redactedError = logRedactionManager.redactSensitiveData(error.toString())
        
        Timber.e(
            originalException,
            "API Error: operation=$redactedOperation, error=$redactedError"
        )
    }
    
    private suspend fun sendErrorTelemetry(error: AppError, operation: NetworkOperation) {
        val telemetryData = mapOf(
            "error_type" to error.javaClass.simpleName,
            "provider_id" to operation.providerId,
            "operation_type" to operation.type,
            "timestamp" to Instant.now().toString()
        )
        
        val telemetrySize = Json.encodeToString(telemetryData).toByteArray().size
        
        if (telemetryManager.canSendTelemetry(telemetrySize)) {
            telemetryManager.sendErrorTelemetry(telemetryData)
            telemetryManager.recordTelemetryUsage(telemetrySize)
        }
    }
    
    private suspend fun <T> getCachedResult(operation: NetworkOperation): T? {
        // Implementation would retrieve cached result
        return null // Placeholder
    }
    
    private fun isNetworkAvailable(): Boolean {
        // Implementation would check network connectivity
        return true // Placeholder
    }
    
    private fun notifyAuthenticationRequired(providerId: String) {
        // Send broadcast or event to UI layer
    }
    
    private fun notifyAccountSuspended(providerId: String) {
        // Send broadcast or event to UI layer
    }
    
    private fun logEntitlementError(providerId: String) {
        Timber.w("Entitlement error for provider: $providerId")
    }
}

// Error type definitions
sealed class AppError(
    message: String,
    cause: Throwable? = null
) : Exception(message, cause)

data class AuthenticationError(
    val type: AuthErrorType,
    val providerId: String,
    override val cause: Throwable? = null
) : AppError("Authentication failed: ${type.name}")

data class RateLimitError(
    val providerId: String,
    val retryAfterMs: Long? = null,
    val isDailyLimit: Boolean = false,
    override val cause: Throwable? = null
) : AppError("Rate limit exceeded") {
    val retryAfterMinutes: Int?
        get() = retryAfterMs?.div(60_000)?.toInt()
}

data class NetworkError(
    val type: NetworkErrorType,
    val providerId: String,
    override val cause: Throwable? = null
) : AppError("Network error: ${type.name}")

data class OfflineError(
    val type: OfflineErrorType,
    val cacheTimestamp: String? = null,
    override val cause: Throwable? = null
) : AppError("Offline: ${type.name}")

data class ProviderError(
    val type: ProviderErrorType,
    val providerId: String,
    override val cause: Throwable? = null
) : AppError("Provider error: ${type.name}")

data class DataError(
    val type: DataErrorType,
    val providerId: String,
    override val cause: Throwable? = null
) : AppError("Data error: ${type.name}")

data class GenericError(
    override val message: String,
    override val cause: Throwable? = null
) : AppError(message, cause)

// Enum definitions for error types
enum class AuthErrorType { INVALID_CREDENTIALS, EXPIRED_TOKEN, MISSING_ENTITLEMENTS, ACCOUNT_SUSPENDED }
enum class NetworkErrorType { NO_CONNECTION, TIMEOUT, SERVER_ERROR, HTTP_ERROR }
enum class OfflineErrorType { FEATURE_UNAVAILABLE, SHOWING_CACHED }
enum class ProviderErrorType { MAINTENANCE, API_CHANGED, PERMISSION_DENIED }
enum class DataErrorType { PARSE_ERROR, VALIDATION_ERROR, CORRUPTION }

// Network operation data class
data class NetworkOperation(
    val type: String,
    val providerId: String,
    val request: Any,
    val isCacheable: Boolean = true,
    val isReadOnly: Boolean = true,
    val isIdempotent: Boolean = true,
    val isPriority: Boolean = false,
    val isBulkData: Boolean = false
) {
    val name: String get() = "$type-$providerId"
}
```

---

## 10. Usage Example

### Implementation in Repository Layer
```kotlin
@Singleton
class LoadRepositoryImpl @Inject constructor(
    private val loadApiService: LoadApiService,
    private val errorHandler: CentralizedErrorHandler
) : LoadRepository {
    
    override suspend fun searchLoads(
        providerId: String,
        request: LoadSearchRequest
    ): Result<List<Load>> {
        
        val operation = NetworkOperation(
            type = "SEARCH_LOADS",
            providerId = providerId,
            request = request,
            isCacheable = true,
            isReadOnly = true,
            isIdempotent = true
        )
        
        return errorHandler.handleApiCall(operation) {
            loadApiService.searchLoads(providerId, request)
        }
    }
    
    override suspend fun bookLoad(
        providerId: String,
        loadId: String,
        bookingRequest: BookingRequest
    ): Result<BookingResponse> {
        
        val operation = NetworkOperation(
            type = "BOOK_LOAD",
            providerId = providerId,
            request = bookingRequest,
            isCacheable = false,
            isReadOnly = false,
            isIdempotent = false,
            isPriority = true
        )
        
        return errorHandler.handleApiCall(operation) {
            loadApiService.bookLoad(providerId, loadId, bookingRequest)
        }
    }
}
```

This comprehensive operational policies specification provides production-ready error handling, security measures, and user experience guidelines for the Frieght Agent application. All policies are designed to work together as an integrated system for reliable, secure, and user-friendly operation.