# Notification System Specification: Frieght Agent

## Overview

This document defines the comprehensive notification and digest delivery system for the Frieght Agent application, supporting multi-channel delivery through Firebase Cloud Messaging (FCM) and SMS via Twilio, with intelligent prioritization and deep linking capabilities.

## Architecture Components

### Delivery Channels

1. **Firebase Cloud Messaging (FCM)**
   - Project: `freight-agent`
   - Primary delivery method for app users
   - Rich notifications with images and actions
   - Deep linking support

2. **SMS via Twilio Proxy**
   - Server-side Twilio integration
   - Fallback for critical alerts
   - Shortened URLs for mobile-friendly links
   - Opt-in required for compliance

### Notification Types

1. **Instant Alerts**: High-value loads requiring immediate attention
2. **Digest Summaries**: Batched updates delivered twice daily
3. **System Notifications**: App updates and service announcements
4. **Marketing Messages**: Promotional content (opt-in)

## Firebase Cloud Messaging Configuration

### FCM Project Setup

```json
{
  "project_info": {
    "project_id": "freight-agent",
    "project_number": "123456789012",
    "firebase_url": "https://freight-agent.firebaseio.com"
  },
  "client": [
    {
      "client_info": {
        "mobilesdk_app_id": "1:123456789012:android:abcdef123456",
        "android_client_info": {
          "package_name": "com.freightagent.app"
        }
      }
    }
  ],
  "configuration_version": "1"
}
```

### FCM Service Implementation

```kotlin
@AndroidEntryPoint
class FreightAgentFirebaseMessagingService : FirebaseMessagingService() {

    @Inject
    lateinit var notificationManager: FreightNotificationManager
    
    @Inject
    lateinit var deepLinkHandler: DeepLinkHandler
    
    @Inject
    lateinit var analyticsManager: AnalyticsManager

    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        super.onMessageReceived(remoteMessage)
        
        Log.d(TAG, "FCM message received from: ${remoteMessage.from}")
        
        // Track message receipt
        analyticsManager.trackEvent("fcm_message_received") {
            put("message_id", remoteMessage.messageId ?: "unknown")
            put("from", remoteMessage.from ?: "unknown")
            put("message_type", remoteMessage.data["type"] ?: "unknown")
        }

        // Handle data payload
        if (remoteMessage.data.isNotEmpty()) {
            handleDataMessage(remoteMessage.data)
        }

        // Handle notification payload (when app is in foreground)
        remoteMessage.notification?.let { notification ->
            handleNotificationMessage(notification, remoteMessage.data)
        }
    }

    override fun onNewToken(token: String) {
        super.onNewToken(token)
        Log.d(TAG, "FCM token refreshed: $token")
        
        // Send token to server
        CoroutineScope(Dispatchers.IO).launch {
            try {
                // Implementation would send token to backend
                sendTokenToServer(token)
            } catch (e: Exception) {
                Log.e(TAG, "Failed to send FCM token to server", e)
            }
        }
    }

    private fun handleDataMessage(data: Map<String, String>) {
        val messageType = data["type"] ?: return
        
        when (messageType) {
            "instant_alert" -> handleInstantAlert(data)
            "digest" -> handleDigest(data)
            "system_notification" -> handleSystemNotification(data)
            else -> Log.w(TAG, "Unknown message type: $messageType")
        }
    }

    private fun handleInstantAlert(data: Map<String, String>) {
        try {
            val alertPayload = Json.decodeFromString<InstantAlertPayload>(
                data["payload"] ?: return
            )
            
            notificationManager.showInstantAlert(alertPayload)
            
            // Track alert delivery
            analyticsManager.trackEvent("instant_alert_delivered") {
                put("load_id", alertPayload.load.id)
                put("rpm", alertPayload.load.rateInfo.rpm)
                put("deadhead_miles", alertPayload.load.deadheadMiles)
            }
            
        } catch (e: Exception) {
            Log.e(TAG, "Failed to handle instant alert", e)
        }
    }

    private fun handleDigest(data: Map<String, String>) {
        try {
            val digestPayload = Json.decodeFromString<DigestPayload>(
                data["payload"] ?: return
            )
            
            notificationManager.showDigest(digestPayload)
            
        } catch (e: Exception) {
            Log.e(TAG, "Failed to handle digest", e)
        }
    }

    private fun handleNotificationMessage(
        notification: RemoteMessage.Notification,
        data: Map<String, String>
    ) {
        // Create notification when app is in foreground
        val deepLink = data["deep_link"]
        
        notificationManager.showGenericNotification(
            title = notification.title ?: "Frieght Agent",
            body = notification.body ?: "",
            deepLink = deepLink
        )
    }
}
```

## Notification Channels and Priorities

### Android Notification Channels

```kotlin
@Singleton
class NotificationChannelManager @Inject constructor(
    @ApplicationContext private val context: Context
) {
    
    companion object {
        const val CHANNEL_INSTANT_ALERTS = "instant_alerts"
        const val CHANNEL_DIGESTS = "digests"
        const val CHANNEL_SYSTEM = "system"
        const val CHANNEL_MARKETING = "marketing"
    }

    fun createNotificationChannels() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channels = listOf(
                createInstantAlertsChannel(),
                createDigestsChannel(),
                createSystemChannel(),
                createMarketingChannel()
            )

            val notificationManager = context.getSystemService(NotificationManager::class.java)
            channels.forEach { channel ->
                notificationManager.createNotificationChannel(channel)
            }
        }
    }

    @RequiresApi(Build.VERSION_CODES.O)
    private fun createInstantAlertsChannel(): NotificationChannel {
        return NotificationChannel(
            CHANNEL_INSTANT_ALERTS,
            "Instant Load Alerts",
            NotificationManager.IMPORTANCE_HIGH
        ).apply {
            description = "High-priority alerts for time-sensitive loads"
            enableLights(true)
            lightColor = Color.RED
            enableVibration(true)
            vibrationPattern = longArrayOf(0, 300, 200, 300)
            setBypassDnd(true) // Allow during Do Not Disturb
            setShowBadge(true)
        }
    }

    @RequiresApi(Build.VERSION_CODES.O)
    private fun createDigestsChannel(): NotificationChannel {
        return NotificationChannel(
            CHANNEL_DIGESTS,
            "Load Digests",
            NotificationManager.IMPORTANCE_DEFAULT
        ).apply {
            description = "Daily summaries of available loads"
            enableLights(false)
            enableVibration(true)
            vibrationPattern = longArrayOf(0, 100, 100, 100)
            setShowBadge(true)
        }
    }

    @RequiresApi(Build.VERSION_CODES.O)
    private fun createSystemChannel(): NotificationChannel {
        return NotificationChannel(
            CHANNEL_SYSTEM,
            "System Notifications",
            NotificationManager.IMPORTANCE_DEFAULT
        ).apply {
            description = "App updates and system messages"
            enableLights(false)
            enableVibration(false)
            setShowBadge(false)
        }
    }

    @RequiresApi(Build.VERSION_CODES.O)
    private fun createMarketingChannel(): NotificationChannel {
        return NotificationChannel(
            CHANNEL_MARKETING,
            "Promotions",
            NotificationManager.IMPORTANCE_LOW
        ).apply {
            description = "Promotional offers and updates"
            enableLights(false)
            enableVibration(false)
            setShowBadge(false)
        }
    }
}
```

## Deep Linking Implementation

### URL Scheme Definition

**Base Scheme**: `freightagent://`

**Supported Paths**:
- `freightagent://load/{load_id}` - Navigate to specific load details
- `freightagent://search/{search_id}` - Navigate to saved search
- `freightagent://digest/{digest_id}` - Navigate to digest view
- `freightagent://profile` - Navigate to user profile
- `freightagent://settings` - Navigate to app settings

### AndroidManifest.xml Configuration

```xml
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:launchMode="singleTop">
    
    <!-- Standard app launch -->
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
    
    <!-- Custom deep link scheme -->
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="freightagent" />
    </intent-filter>
    
    <!-- HTTP/HTTPS deep links (for web fallback) -->
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https"
              android:host="app.freightagent.com" />
    </intent-filter>
</activity>
```

### Deep Link Handler Implementation

```kotlin
@Singleton
class DeepLinkHandler @Inject constructor(
    private val loadRepository: LoadRepository,
    private val searchRepository: SavedSearchRepository,
    private val analyticsManager: AnalyticsManager
) {
    
    suspend fun handleDeepLink(uri: Uri): DeepLinkResult {
        return try {
            when (uri.scheme) {
                "freightagent" -> handleCustomScheme(uri)
                "https", "http" -> handleWebScheme(uri)
                else -> DeepLinkResult.Invalid("Unsupported scheme: ${uri.scheme}")
            }
        } catch (e: Exception) {
            Log.e(TAG, "Failed to handle deep link: $uri", e)
            DeepLinkResult.Error(e.message ?: "Unknown error")
        }
    }
    
    private suspend fun handleCustomScheme(uri: Uri): DeepLinkResult {
        val path = uri.path ?: return DeepLinkResult.Invalid("Missing path")
        val pathSegments = path.split("/").filter { it.isNotEmpty() }
        
        if (pathSegments.isEmpty()) {
            return DeepLinkResult.Success(DeepLinkDestination.Home)
        }
        
        when (pathSegments[0]) {
            "load" -> {
                if (pathSegments.size < 2) {
                    return DeepLinkResult.Invalid("Missing load ID")
                }
                
                val loadId = pathSegments[1]
                val load = loadRepository.getLoadById(loadId)
                
                return if (load != null) {
                    trackDeepLinkUsage("load_view", mapOf("load_id" to loadId))
                    DeepLinkResult.Success(DeepLinkDestination.LoadDetails(load))
                } else {
                    DeepLinkResult.NotFound("Load not found: $loadId")
                }
            }
            
            "search" -> {
                if (pathSegments.size < 2) {
                    return DeepLinkResult.Invalid("Missing search ID")
                }
                
                val searchId = pathSegments[1]
                val search = searchRepository.getById(searchId)
                
                return if (search != null) {
                    trackDeepLinkUsage("search_view", mapOf("search_id" to searchId))
                    DeepLinkResult.Success(DeepLinkDestination.SavedSearch(search))
                } else {
                    DeepLinkResult.NotFound("Search not found: $searchId")
                }
            }
            
            "digest" -> {
                val digestId = pathSegments.getOrNull(1) ?: "latest"
                trackDeepLinkUsage("digest_view", mapOf("digest_id" to digestId))
                return DeepLinkResult.Success(DeepLinkDestination.DigestView(digestId))
            }
            
            "profile" -> {
                trackDeepLinkUsage("profile_view")
                return DeepLinkResult.Success(DeepLinkDestination.Profile)
            }
            
            "settings" -> {
                trackDeepLinkUsage("settings_view")
                return DeepLinkResult.Success(DeepLinkDestination.Settings)
            }
            
            else -> DeepLinkResult.Invalid("Unknown path: ${pathSegments[0]}")
        }
    }
    
    private suspend fun handleWebScheme(uri: Uri): DeepLinkResult {
        // Convert web URLs to app deep links
        // e.g., https://app.freightagent.com/load/123 -> freightagent://load/123
        
        val appUri = Uri.parse("freightagent://${uri.path}")
        return handleCustomScheme(appUri)
    }
    
    private fun trackDeepLinkUsage(action: String, params: Map<String, String> = emptyMap()) {
        analyticsManager.trackEvent("deep_link_used") {
            put("action", action)
            params.forEach { (key, value) -> put(key, value) }
            put("timestamp", System.currentTimeMillis())
        }
    }
}

sealed class DeepLinkResult {
    data class Success(val destination: DeepLinkDestination) : DeepLinkResult()
    data class Invalid(val reason: String) : DeepLinkResult()
    data class NotFound(val message: String) : DeepLinkResult()
    data class Error(val message: String) : DeepLinkResult()
}

sealed class DeepLinkDestination {
    object Home : DeepLinkDestination()
    object Profile : DeepLinkDestination()
    object Settings : DeepLinkDestination()
    data class LoadDetails(val load: NormalizedLoad) : DeepLinkDestination()
    data class SavedSearch(val search: SavedSearchEntity) : DeepLinkDestination()
    data class DigestView(val digestId: String) : DeepLinkDestination()
}
```

## Notification Payload Schemas

### Instant Alert Payload

```kotlin
@Serializable
data class InstantAlertPayload(
    val type: String = "instant_alert",
    val load: NormalizedLoad,
    val priority: AlertPriority,
    val expirationTime: Instant,
    val alertCriteria: AlertCriteria,
    val deepLink: String,
    val additionalData: Map<String, String> = emptyMap()
)

@Serializable
data class AlertCriteria(
    val minimumRpm: Double,
    val maximumDeadheadMiles: Double,
    val matchedReason: String
)

enum class AlertPriority {
    CRITICAL,  // RPM >= 3.0, deadhead <= 5
    HIGH,      // RPM >= 2.5, deadhead <= 10
    MEDIUM     // RPM >= 2.0, deadhead <= 15
}
```

### Digest Payload

```kotlin
@Serializable
data class DigestPayload(
    val type: String = "digest",
    val digestId: String,
    val title: String,
    val summary: DigestSummary,
    val loads: List<DigestLoad>,
    val generatedAt: Instant,
    val deepLink: String,
    val scheduledTime: String // e.g., "07:00" or "19:00"
)

@Serializable
data class DigestSummary(
    val totalLoads: Int,
    val averageRpm: Double,
    val topDestinations: List<String>,
    val highValueLoads: Int, // Loads with RPM >= 2.5
    val newLoadsSinceLastDigest: Int
)

@Serializable
data class DigestLoad(
    val id: String,
    val origin: String,
    val destination: String,
    val rateAmount: Double,
    val rpm: Double,
    val deadheadMiles: Double,
    val equipmentType: String,
    val pickupDate: String, // ISO date string
    val isHighPriority: Boolean,
    val deepLink: String
)
```

## Instant Alert Criteria

### Alert Trigger Logic

```kotlin
@Singleton
class AlertCriteriaEvaluator @Inject constructor(
    private val userPreferencesRepository: UserPreferencesRepository
) {
    
    suspend fun shouldTriggerInstantAlert(
        load: NormalizedLoad,
        userId: String
    ): Pair<Boolean, AlertPriority?> {
        
        val userPrefs = userPreferencesRepository.getUserPreferences(userId)
        val alertSettings = userPrefs.alertSettings
        
        // Check if instant alerts are enabled
        if (!alertSettings.instantAlertsEnabled) {
            return false to null
        }
        
        // Apply user's custom criteria if set
        val minRpm = alertSettings.minimumRpm ?: DEFAULT_MIN_RPM
        val maxDeadhead = alertSettings.maximumDeadheadMiles ?: DEFAULT_MAX_DEADHEAD
        
        // Basic criteria check
        if (load.rateInfo.rpm < minRpm || load.deadheadMiles > maxDeadhead) {
            return false to null
        }
        
        // Determine priority level
        val priority = when {
            load.rateInfo.rpm >= 3.0 && load.deadheadMiles <= 5 -> AlertPriority.CRITICAL
            load.rateInfo.rpm >= 2.5 && load.deadheadMiles <= 10 -> AlertPriority.HIGH
            load.rateInfo.rpm >= 2.0 && load.deadheadMiles <= 15 -> AlertPriority.MEDIUM
            else -> null
        }
        
        // Additional criteria checks
        if (priority != null) {
            val additionalChecks = listOf(
                checkInstantAcceptAvailability(load, alertSettings),
                checkEquipmentTypeMatch(load, alertSettings),
                checkLocationPreferences(load, alertSettings),
                checkRateThresholds(load, alertSettings)
            )
            
            if (additionalChecks.any { !it }) {
                return false to null
            }
        }
        
        return (priority != null) to priority
    }
    
    private fun checkInstantAcceptAvailability(
        load: NormalizedLoad,
        settings: AlertSettings
    ): Boolean {
        return if (settings.instantAcceptOnly) {
            load.instantAccept
        } else true
    }
    
    private fun checkEquipmentTypeMatch(
        load: NormalizedLoad,
        settings: AlertSettings
    ): Boolean {
        return if (settings.preferredEquipmentTypes.isNotEmpty()) {
            settings.preferredEquipmentTypes.contains(load.equipmentType)
        } else true
    }
    
    private fun checkLocationPreferences(
        load: NormalizedLoad,
        settings: AlertSettings
    ): Boolean {
        // Check if load is within user's preferred operating radius
        settings.homeBase?.let { homeBase ->
            val originDistance = calculateDistance(
                homeBase.lat, homeBase.lon,
                load.origin.lat, load.origin.lon
            )
            
            val maxRadius = settings.maxOriginRadiusMiles ?: DEFAULT_MAX_RADIUS
            return originDistance <= maxRadius
        }
        
        return true
    }
    
    private fun checkRateThresholds(
        load: NormalizedLoad,
        settings: AlertSettings
    ): Boolean {
        // Check minimum total rate
        settings.minimumTotalRate?.let { minRate ->
            if (load.rateInfo.amount < minRate) {
                return false
            }
        }
        
        return true
    }
    
    companion object {
        private const val DEFAULT_MIN_RPM = 2.0
        private const val DEFAULT_MAX_DEADHEAD = 10.0
        private const val DEFAULT_MAX_RADIUS = 250.0 // miles
    }
}

@Serializable
data class AlertSettings(
    val instantAlertsEnabled: Boolean = true,
    val minimumRpm: Double? = null,
    val maximumDeadheadMiles: Double? = null,
    val minimumTotalRate: Double? = null,
    val instantAcceptOnly: Boolean = false,
    val preferredEquipmentTypes: List<String> = emptyList(),
    val homeBase: LocationPoint? = null,
    val maxOriginRadiusMiles: Double? = null,
    val quietHoursEnabled: Boolean = true
)

@Serializable
data class LocationPoint(
    val lat: Double,
    val lon: Double,
    val address: String
)
```

## Digest Scheduling System

### Digest Generation Service

```kotlin
@Singleton
class DigestService @Inject constructor(
    private val loadRepository: LoadRepository,
    private val savedSearchRepository: SavedSearchRepository,
    private val userPreferencesRepository: UserPreferencesRepository,
    private val notificationScheduler: NotificationScheduler
) {
    
    companion object {
        val MORNING_DIGEST_TIME = LocalTime(7, 0) // 07:00
        val EVENING_DIGEST_TIME = LocalTime(19, 0) // 19:00
    }
    
    suspend fun scheduleDigests() {
        val users = userPreferencesRepository.getUsersWithDigestEnabled()
        
        users.forEach { user ->
            scheduleMorningDigest(user.userId)
            scheduleEveningDigest(user.userId)
        }
    }
    
    private suspend fun scheduleMorningDigest(userId: String) {
        val userPrefs = userPreferencesRepository.getUserPreferences(userId)
        val userTimezone = TimeZone.of(userPrefs.timezone ?: "UTC")
        
        val now = Clock.System.now().toLocalDateTime(userTimezone)
        var nextMorning = now.date.atTime(MORNING_DIGEST_TIME)
        
        // If current time is past morning digest time, schedule for tomorrow
        if (now.time > MORNING_DIGEST_TIME) {
            nextMorning = nextMorning.date.plus(1, DateTimeUnit.DAY).atTime(MORNING_DIGEST_TIME)
        }
        
        val nextMorningInstant = nextMorning.toInstant(userTimezone)
        
        notificationScheduler.scheduleDigestGeneration(
            userId = userId,
            scheduledTime = nextMorningInstant,
            digestType = DigestType.MORNING
        )
    }
    
    private suspend fun scheduleEveningDigest(userId: String) {
        val userPrefs = userPreferencesRepository.getUserPreferences(userId)
        val userTimezone = TimeZone.of(userPrefs.timezone ?: "UTC")
        
        val now = Clock.System.now().toLocalDateTime(userTimezone)
        var nextEvening = now.date.atTime(EVENING_DIGEST_TIME)
        
        // If current time is past evening digest time, schedule for tomorrow
        if (now.time > EVENING_DIGEST_TIME) {
            nextEvening = nextEvening.date.plus(1, DateTimeUnit.DAY).atTime(EVENING_DIGEST_TIME)
        }
        
        val nextEveningInstant = nextEvening.toInstant(userTimezone)
        
        notificationScheduler.scheduleDigestGeneration(
            userId = userId,
            scheduledTime = nextEveningInstant,
            digestType = DigestType.EVENING
        )
    }
    
    suspend fun generateDigest(userId: String, digestType: DigestType): DigestPayload {
        val activeSearches = savedSearchRepository.getActiveSearchesByUser(userId)
        val cutoffTime = when (digestType) {
            DigestType.MORNING -> {
                // Morning digest: loads from previous evening to now
                Clock.System.now().minus(12, DateTimeUnit.HOUR)
            }
            DigestType.EVENING -> {
                // Evening digest: loads from morning to now  
                Clock.System.now().minus(12, DateTimeUnit.HOUR)
            }
        }
        
        val recentLoads = mutableListOf<NormalizedLoad>()
        
        // Aggregate loads from all active searches
        activeSearches.forEach { search ->
            val searchCriteria = Json.decodeFromString<LoadSearchRequest>(search.searchCriteria)
            val searchResults = loadRepository.getRecentLoadsForCriteria(
                criteria = searchCriteria,
                since = cutoffTime
            )
            recentLoads.addAll(searchResults)
        }
        
        // Remove duplicates and sort by posting time
        val uniqueLoads = recentLoads
            .distinctBy { it.id }
            .sortedByDescending { it.postingTime }
            .take(20) // Limit digest size
        
        val summary = generateDigestSummary(uniqueLoads, cutoffTime)
        val digestLoads = uniqueLoads.map { load -> mapToDigestLoad(load) }
        
        val digestTitle = when (digestType) {
            DigestType.MORNING -> "Good Morning! ${uniqueLoads.size} loads available"
            DigestType.EVENING -> "Evening Update: ${uniqueLoads.size} new loads today"
        }
        
        val scheduledTime = when (digestType) {
            DigestType.MORNING -> "07:00"
            DigestType.EVENING -> "19:00"
        }
        
        return DigestPayload(
            digestId = UUID.randomUUID().toString(),
            title = digestTitle,
            summary = summary,
            loads = digestLoads,
            generatedAt = Clock.System.now(),
            deepLink = "freightagent://digest/latest",
            scheduledTime = scheduledTime
        )
    }
    
    private suspend fun generateDigestSummary(
        loads: List<NormalizedLoad>,
        since: Instant
    ): DigestSummary {
        val averageRpm = if (loads.isNotEmpty()) {
            loads.map { it.rateInfo.rpm }.average()
        } else 0.0
        
        val topDestinations = loads
            .groupBy { it.destination.address.split(",").lastOrNull()?.trim() ?: "Unknown" }
            .entries
            .sortedByDescending { it.value.size }
            .take(3)
            .map { it.key }
        
        val highValueLoads = loads.count { it.rateInfo.rpm >= 2.5 }
        val newLoads = loads.count { it.postingTime > since }
        
        return DigestSummary(
            totalLoads = loads.size,
            averageRpm = averageRpm,
            topDestinations = topDestinations,
            highValueLoads = highValueLoads,
            newLoadsSinceLastDigest = newLoads
        )
    }
    
    private fun mapToDigestLoad(load: NormalizedLoad): DigestLoad {
        return DigestLoad(
            id = load.id,
            origin = "${load.origin.address.split(",")[0]}, ${load.origin.address.split(",")[1]}",
            destination = "${load.destination.address.split(",")[0]}, ${load.destination.address.split(",")[1]}",
            rateAmount = load.rateInfo.amount,
            rpm = load.rateInfo.rpm,
            deadheadMiles = load.deadheadMiles,
            equipmentType = load.equipmentType,
            pickupDate = load.pickupDate.toString().split("T")[0], // ISO date only
            isHighPriority = load.rateInfo.rpm >= 2.5 && load.deadheadMiles <= 10,
            deepLink = "freightagent://load/${load.id}"
        )
    }
}

enum class DigestType {
    MORNING,
    EVENING
}
```

## Sample FCM Payloads

### Instant Alert FCM Message

```json
{
  "message": {
    "token": "user_fcm_token_here",
    "notification": {
      "title": "🚛 High-Value Load Alert",
      "body": "NYC → LA | $4,200 @ $2.8/mi | 15mi deadhead",
      "image": "https://cdn.freightagent.com/images/load-alert-icon.png"
    },
    "data": {
      "type": "instant_alert",
      "priority": "HIGH",
      "deep_link": "freightagent://load/PROVIDER_1_LOAD_12345",
      "payload": "{\"type\":\"instant_alert\",\"load\":{\"id\":\"PROVIDER_1_LOAD_12345\",\"origin\":{\"lat\":40.7128,\"lon\":-74.0060,\"address\":\"New York, NY\"},\"destination\":{\"lat\":34.0522,\"lon\":-118.2437,\"address\":\"Los Angeles, CA\"},\"rateInfo\":{\"amount\":4200.0,\"currency\":\"USD\",\"rpm\":2.8},\"deadheadMiles\":15.0,\"equipmentType\":\"Van\",\"instantAccept\":true},\"priority\":\"HIGH\",\"deepLink\":\"freightagent://load/PROVIDER_1_LOAD_12345\"}"
    },
    "android": {
      "priority": "high",
      "notification": {
        "channel_id": "instant_alerts",
        "priority": "high",
        "default_sound": true,
        "default_vibrate_timings": false,
        "vibrate_timings": ["0s", "0.3s", "0.2s", "0.3s"],
        "default_light_settings": false,
        "light_settings": {
          "color": {
            "red": 1.0,
            "green": 0.0,
            "blue": 0.0,
            "alpha": 1.0
          },
          "light_on_duration": "1s",
          "light_off_duration": "0.5s"
        },
        "sticky": false,
        "local_only": false,
        "click_action": "freightagent://load/PROVIDER_1_LOAD_12345"
      }
    }
  }
}
```

### Digest FCM Message

```json
{
  "message": {
    "token": "user_fcm_token_here",
    "notification": {
      "title": "🌅 Morning Load Digest",
      "body": "12 new loads available | Avg $2.3/mi | 5 high-value opportunities",
      "image": "https://cdn.freightagent.com/images/digest-morning.png"
    },
    "data": {
      "type": "digest",
      "scheduled_time": "07:00",
      "deep_link": "freightagent://digest/morning_2024_01_15",
      "payload": "{\"type\":\"digest\",\"digestId\":\"morning_2024_01_15\",\"title\":\"Good Morning! 12 loads available\",\"summary\":{\"totalLoads\":12,\"averageRpm\":2.3,\"topDestinations\":[\"CA\",\"TX\",\"FL\"],\"highValueLoads\":5,\"newLoadsSinceLastDigest\":8},\"loads\":[...],\"generatedAt\":\"2024-01-15T12:00:00Z\",\"deepLink\":\"freightagent://digest/morning_2024_01_15\",\"scheduledTime\":\"07:00\"}"
    },
    "android": {
      "priority": "normal",
      "notification": {
        "channel_id": "digests",
        "priority": "default",
        "default_sound": true,
        "default_vibrate_timings": true,
        "click_action": "freightagent://digest/morning_2024_01_15"
      }
    }
  }
}
```

## Server-Side Implementation

### Multi-Channel Notification Service (Pseudocode)

```python
# Server-side pseudocode for dual-channel delivery

class NotificationService:
    def __init__(self):
        self.fcm_client = FCMClient(project_id="freight-agent")
        self.twilio_client = TwilioClient(
            account_sid=os.getenv("TWILIO_ACCOUNT_SID"),
            auth_token=os.getenv("TWILIO_AUTH_TOKEN")
        )
        self.url_shortener = URLShortenerService()
    
    async def send_instant_alert(self, user_id: str, load: Load) -> NotificationResult:
        """Send instant alert via FCM and optionally SMS"""
        
        user_preferences = await self.get_user_preferences(user_id)
        
        # Prepare notification content
        alert_payload = InstantAlertPayload(
            load=load,
            priority=self.calculate_priority(load),
            deep_link=f"freightagent://load/{load.id}"
        )
        
        results = []
        
        # Send FCM notification (primary channel)
        if user_preferences.fcm_enabled:
            fcm_result = await self.send_fcm_alert(user_id, alert_payload)
            results.append(fcm_result)
        
        # Send SMS notification (fallback/complement)
        if user_preferences.sms_enabled and self.should_send_sms(alert_payload.priority):
            sms_result = await self.send_sms_alert(user_id, load)
            results.append(sms_result)
        
        # Log delivery results
        await self.log_notification_delivery(user_id, alert_payload.load.id, results)
        
        return NotificationResult(
            success=any(r.success for r in results),
            channels_attempted=len(results),
            channels_succeeded=sum(1 for r in results if r.success),
            details=results
        )
    
    async def send_fcm_alert(self, user_id: str, alert_payload: InstantAlertPayload) -> ChannelResult:
        """Send FCM notification"""
        try:
            user_tokens = await self.get_user_fcm_tokens(user_id)
            
            if not user_tokens:
                return ChannelResult(
                    channel="FCM",
                    success=False,
                    error="No FCM tokens found"
                )
            
            load = alert_payload.load
            
            # Prepare FCM message
            message = {
                "tokens": user_tokens,
                "notification": {
                    "title": f"🚛 High-Value Load Alert",
                    "body": f"{load.origin_city} → {load.destination_city} | ${load.rate_amount:,.0f} @ ${load.rpm:.1f}/mi | {load.deadhead_miles:.0f}mi deadhead"
                },
                "data": {
                    "type": "instant_alert",
                    "priority": alert_payload.priority.name,
                    "deep_link": alert_payload.deep_link,
                    "payload": json.dumps(alert_payload.to_dict())
                },
                "android": {
                    "priority": "high",
                    "notification": {
                        "channel_id": "instant_alerts",
                        "click_action": alert_payload.deep_link
                    }
                }
            }
            
            response = await self.fcm_client.send_multicast(message)
            
            # Handle token cleanup for failed/invalid tokens
            await self.cleanup_invalid_tokens(user_id, response.failed_tokens)
            
            return ChannelResult(
                channel="FCM",
                success=response.success_count > 0,
                delivered_count=response.success_count,
                failed_count=response.failure_count,
                message_id=response.message_id
            )
            
        except Exception as e:
            return ChannelResult(
                channel="FCM",
                success=False,
                error=str(e)
            )
    
    async def send_sms_alert(self, user_id: str, load: Load) -> ChannelResult:
        """Send SMS notification via Twilio"""
        try:
            user_phone = await self.get_user_phone_number(user_id)
            
            if not user_phone:
                return ChannelResult(
                    channel="SMS",
                    success=False,
                    error="No phone number on file"
                )
            
            # Generate short URL for deep link
            deep_link = f"freightagent://load/{load.id}"
            short_url = await self.url_shortener.shorten(deep_link)
            
            # Compose SMS message (160 char limit consideration)
            sms_body = (
                f"🚛 LOAD ALERT: {load.origin_city}→{load.destination_city} "
                f"${load.rate_amount:,.0f} @ ${load.rpm:.1f}/mi "
                f"DH:{load.deadhead_miles:.0f}mi {short_url}"
            )
            
            # Send via Twilio
            message = await self.twilio_client.messages.create(
                from_=os.getenv("TWILIO_PHONE_NUMBER"),
                to=user_phone,
                body=sms_body
            )
            
            return ChannelResult(
                channel="SMS",
                success=message.status in ["queued", "sent"],
                message_id=message.sid,
                cost=message.price
            )
            
        except Exception as e:
            return ChannelResult(
                channel="SMS",
                success=False,
                error=str(e)
            )
    
    async def send_digest(self, user_id: str, digest_payload: DigestPayload) -> NotificationResult:
        """Send digest notification (primarily FCM)"""
        
        user_preferences = await self.get_user_preferences(user_id)
        
        if not user_preferences.digest_enabled:
            return NotificationResult(success=False, error="Digests disabled")
        
        # Digests are typically sent via FCM only (no SMS unless critical)
        fcm_result = await self.send_fcm_digest(user_id, digest_payload)
        
        return NotificationResult(
            success=fcm_result.success,
            channels_attempted=1,
            channels_succeeded=1 if fcm_result.success else 0,
            details=[fcm_result]
        )
    
    async def send_fcm_digest(self, user_id: str, digest_payload: DigestPayload) -> ChannelResult:
        """Send digest via FCM"""
        try:
            user_tokens = await self.get_user_fcm_tokens(user_id)
            
            message = {
                "tokens": user_tokens,
                "notification": {
                    "title": digest_payload.title,
                    "body": f"{digest_payload.summary.total_loads} loads | Avg ${digest_payload.summary.average_rpm:.1f}/mi | {digest_payload.summary.high_value_loads} high-value"
                },
                "data": {
                    "type": "digest",
                    "scheduled_time": digest_payload.scheduled_time,
                    "deep_link": digest_payload.deep_link,
                    "payload": json.dumps(digest_payload.to_dict())
                },
                "android": {
                    "priority": "normal",
                    "notification": {
                        "channel_id": "digests",
                        "click_action": digest_payload.deep_link
                    }
                }
            }
            
            response = await self.fcm_client.send_multicast(message)
            
            return ChannelResult(
                channel="FCM",
                success=response.success_count > 0,
                delivered_count=response.success_count,
                failed_count=response.failure_count
            )
            
        except Exception as e:
            return ChannelResult(
                channel="FCM",
                success=False,
                error=str(e)
            )
    
    def should_send_sms(self, priority: AlertPriority) -> bool:
        """Determine if SMS should be sent based on alert priority"""
        return priority in [AlertPriority.CRITICAL, AlertPriority.HIGH]
    
    def calculate_priority(self, load: Load) -> AlertPriority:
        """Calculate alert priority based on load characteristics"""
        if load.rpm >= 3.0 and load.deadhead_miles <= 5:
            return AlertPriority.CRITICAL
        elif load.rpm >= 2.5 and load.deadhead_miles <= 10:
            return AlertPriority.HIGH
        elif load.rpm >= 2.0 and load.deadhead_miles <= 15:
            return AlertPriority.MEDIUM
        else:
            return AlertPriority.LOW

# Data classes for results
@dataclass
class NotificationResult:
    success: bool
    channels_attempted: int
    channels_succeeded: int
    details: List[ChannelResult]
    error: Optional[str] = None

@dataclass
class ChannelResult:
    channel: str
    success: bool
    delivered_count: int = 0
    failed_count: int = 0
    message_id: Optional[str] = None
    cost: Optional[float] = None
    error: Optional[str] = None
```

## Testing Framework

### Notification Testing

```kotlin
@RunWith(AndroidJUnit4::class)
class NotificationSystemTest {
    
    @Mock
    private lateinit var fcmService: FirebaseMessagingService
    
    @Mock 
    private lateinit var notificationManager: FreightNotificationManager
    
    @Test
    fun `FCM instant alert creates high priority notification`() {
        // Arrange
        val alertPayload = InstantAlertPayload(
            load = MockDataFactory.createHighValueLoad(),
            priority = AlertPriority.HIGH,
            deepLink = "freightagent://load/test-123"
        )
        
        val remoteMessage = RemoteMessage.Builder("test-sender")
            .setData(mapOf(
                "type" to "instant_alert",
                "payload" to Json.encodeToString(alertPayload)
            ))
            .build()
        
        // Act
        fcmService.onMessageReceived(remoteMessage)
        
        // Assert
        verify(notificationManager).showInstantAlert(alertPayload)
    }
    
    @Test 
    fun `deep link handler navigates to correct load`() = runTest {
        // Arrange
        val loadId = "TEST_LOAD_123"
        val uri = Uri.parse("freightagent://load/$loadId")
        val mockLoad = MockDataFactory.createSampleLoad()
        
        whenever(loadRepository.getLoadById(loadId))
            .thenReturn(mockLoad)
        
        // Act
        val result = deepLinkHandler.handleDeepLink(uri)
        
        // Assert
        assertTrue(result is DeepLinkResult.Success)
        val destination = (result as DeepLinkResult.Success).destination
        assertTrue(destination is DeepLinkDestination.LoadDetails)
    }
    
    @Test
    fun `digest generation includes correct load summary`() = runTest {
        // Arrange
        val userId = "test-user"
        val mockLoads = listOf(
            MockDataFactory.createSampleLoad(rpm = 2.5),
            MockDataFactory.createSampleLoad(rpm = 3.0),
            MockDataFactory.createSampleLoad(rpm = 1.8)
        )
        
        whenever(loadRepository.getRecentLoadsForCriteria(any(), any()))
            .thenReturn(mockLoads)
        
        // Act
        val digest = digestService.generateDigest(userId, DigestType.MORNING)
        
        // Assert
        assertEquals(3, digest.summary.totalLoads)
        assertEquals(2, digest.summary.highValueLoads) // RPM >= 2.5
        assertTrue(digest.summary.averageRpm > 2.0)
    }
}
```

---

*Notification System Specification v1.0 - Created 2025-09-14*
*Classification: Internal Use - System Architecture*