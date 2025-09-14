# Background Scheduling Specification: WorkManager Integration

## Overview

This document defines the background scheduling architecture for the Frieght Agent application using Android WorkManager to handle saved search polling, digest generation, and notification delivery with intelligent resource management and user experience optimization.

## Architecture Components

### WorkManager Job Types

1. **SavedSearchPollWorker**: Polls provider APIs for new loads matching saved search criteria
2. **DigestGeneratorWorker**: Aggregates polling results into digestible notifications
3. **DataUsageTrackerWorker**: Monitors and enforces daily data usage limits
4. **MaintenanceWorker**: Cleanup old data and optimize database

### Job Constraints and Policies

#### Network Requirements
- **Required**: Active network connection (WiFi or cellular)
- **Preferred**: Unmetered network (WiFi) for large data operations
- **Fallback**: Cellular with data usage tracking

#### Battery Optimization
- **Respect**: Battery saver mode and Doze optimization
- **Constraints**: Not charging required, but preferred for intensive operations
- **Adaptive**: Reduce frequency during low battery conditions

#### Retry and Backoff Policy
- **Algorithm**: Exponential backoff with jitter
- **Base Delay**: 2 seconds
- **Max Delay**: 30 seconds
- **Max Attempts**: 3 retries per job
- **Backoff Multiplier**: 2.0

## Database Schema

### Saved Search Entity

```kotlin
@Entity(tableName = "saved_searches")
data class SavedSearchEntity(
    @PrimaryKey
    val id: String = UUID.randomUUID().toString(),
    
    @ColumnInfo(name = "user_id")
    val userId: String,
    
    @ColumnInfo(name = "search_name")
    val searchName: String,
    
    @ColumnInfo(name = "search_criteria")
    val searchCriteria: String, // JSON serialized LoadSearchRequest
    
    @ColumnInfo(name = "polling_frequency")
    val pollingFrequency: PollingFrequency,
    
    @ColumnInfo(name = "is_active")
    val isActive: Boolean = true,
    
    @ColumnInfo(name = "last_polled_at")
    val lastPolledAt: Instant? = null,
    
    @ColumnInfo(name = "next_poll_at")
    val nextPollAt: Instant? = null,
    
    @ColumnInfo(name = "created_at")
    val createdAt: Instant = Clock.System.now(),
    
    @ColumnInfo(name = "updated_at")
    val updatedAt: Instant = Clock.System.now(),
    
    @ColumnInfo(name = "notification_settings")
    val notificationSettings: String, // JSON serialized NotificationSettings
    
    @ColumnInfo(name = "quiet_hours_enabled")
    val quietHoursEnabled: Boolean = true
)

enum class PollingFrequency(val intervalMinutes: Long) {
    HIGH(15),    // Every 15 minutes
    MEDIUM(60),  // Every hour
    LOW(360)     // Every 6 hours
}
```

### Work Schedule Entity

```kotlin
@Entity(tableName = "work_schedules")
data class WorkScheduleEntity(
    @PrimaryKey
    val id: String = UUID.randomUUID().toString(),
    
    @ColumnInfo(name = "saved_search_id")
    val savedSearchId: String,
    
    @ColumnInfo(name = "work_request_id")
    val workRequestId: String,
    
    @ColumnInfo(name = "work_type")
    val workType: WorkType,
    
    @ColumnInfo(name = "scheduled_at")
    val scheduledAt: Instant,
    
    @ColumnInfo(name = "status")
    val status: WorkStatus,
    
    @ColumnInfo(name = "retry_count")
    val retryCount: Int = 0,
    
    @ColumnInfo(name = "last_execution_at")
    val lastExecutionAt: Instant? = null,
    
    @ColumnInfo(name = "next_execution_at")
    val nextExecutionAt: Instant? = null,
    
    @ColumnInfo(name = "execution_result")
    val executionResult: String? = null // JSON result or error message
)

enum class WorkType {
    POLL_SAVED_SEARCH,
    GENERATE_DIGEST,
    TRACK_DATA_USAGE,
    MAINTENANCE
}

enum class WorkStatus {
    SCHEDULED,
    RUNNING,
    SUCCEEDED,
    FAILED,
    CANCELLED
}
```

### Data Usage Tracking Entity

```kotlin
@Entity(tableName = "data_usage")
data class DataUsageEntity(
    @PrimaryKey
    val id: String = UUID.randomUUID().toString(),
    
    @ColumnInfo(name = "user_id")
    val userId: String,
    
    @ColumnInfo(name = "date")
    val date: LocalDate,
    
    @ColumnInfo(name = "bytes_downloaded")
    val bytesDownloaded: Long = 0,
    
    @ColumnInfo(name = "bytes_uploaded")
    val bytesUploaded: Long = 0,
    
    @ColumnInfo(name = "api_calls_made")
    val apiCallsMade: Int = 0,
    
    @ColumnInfo(name = "last_updated_at")
    val lastUpdatedAt: Instant = Clock.System.now()
) {
    companion object {
        const val DAILY_LIMIT_BYTES = 50 * 1024 * 1024 // 50 MB
        const val WARNING_THRESHOLD_BYTES = 40 * 1024 * 1024 // 40 MB (80% of limit)
    }
    
    val totalBytes: Long get() = bytesDownloaded + bytesUploaded
    val isOverLimit: Boolean get() = totalBytes > DAILY_LIMIT_BYTES
    val isNearLimit: Boolean get() = totalBytes > WARNING_THRESHOLD_BYTES
}
```

## Worker Implementation

### SavedSearchPollWorker

```kotlin
@HiltWorker
class SavedSearchPollWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted workerParams: WorkerParameters,
    private val savedSearchRepository: SavedSearchRepository,
    private val aggregatedLoadService: AggregatedLoadService,
    private val dataUsageTracker: DataUsageTracker,
    private val notificationManager: NotificationManager,
    private val quietHoursManager: QuietHoursManager
) : CoroutineWorker(context, workerParams) {

    @AssistedFactory
    interface Factory {
        fun create(context: Context, params: WorkerParameters): SavedSearchPollWorker
    }

    companion object {
        const val KEY_SAVED_SEARCH_ID = "saved_search_id"
        const val KEY_USER_ID = "user_id"
        const val WORK_NAME_PREFIX = "poll_saved_search_"
        
        fun createWorkRequest(
            savedSearch: SavedSearchEntity,
            delayMinutes: Long = 0
        ): OneTimeWorkRequest {
            val constraints = Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .setRequiresBatteryNotLow(false) // Allow on low battery for time-sensitive alerts
                .build()

            val inputData = Data.Builder()
                .putString(KEY_SAVED_SEARCH_ID, savedSearch.id)
                .putString(KEY_USER_ID, savedSearch.userId)
                .build()

            return OneTimeWorkRequestBuilder<SavedSearchPollWorker>()
                .setConstraints(constraints)
                .setInputData(inputData)
                .setInitialDelay(delayMinutes, TimeUnit.MINUTES)
                .setBackoffCriteria(
                    BackoffPolicy.EXPONENTIAL,
                    Duration.ofSeconds(2),
                    TimeUnit.SECONDS
                )
                .build()
        }
    }

    override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
        try {
            val savedSearchId = inputData.getString(KEY_SAVED_SEARCH_ID)
                ?: return@withContext Result.failure()
            
            val userId = inputData.getString(KEY_USER_ID)
                ?: return@withContext Result.failure()

            // Check quiet hours
            if (quietHoursManager.isInQuietHours()) {
                val nextAllowedTime = quietHoursManager.getNextAllowedExecutionTime()
                Log.i(TAG, "Skipping poll due to quiet hours. Next execution: $nextAllowedTime")
                return@withContext Result.retry()
            }

            // Check data usage limits
            if (dataUsageTracker.isOverDailyLimit(userId)) {
                Log.w(TAG, "Daily data limit exceeded for user: $userId")
                return@withContext Result.success() // Don't retry until tomorrow
            }

            val savedSearch = savedSearchRepository.getById(savedSearchId)
                ?: return@withContext Result.failure()

            if (!savedSearch.isActive) {
                Log.i(TAG, "Saved search is inactive: $savedSearchId")
                return@withContext Result.success()
            }

            // Deserialize search criteria
            val searchRequest = Json.decodeFromString<LoadSearchRequest>(savedSearch.searchCriteria)
            
            // Track data usage
            val initialBytes = dataUsageTracker.getCurrentUsage(userId)
            
            // Execute search
            val searchResult = aggregatedLoadService.searchLoads(
                request = searchRequest,
                pagination = PaginationParams(limit = 50) // Limit results for mobile
            )

            val finalBytes = dataUsageTracker.getCurrentUsage(userId)
            val bytesUsed = finalBytes - initialBytes
            
            searchResult.fold(
                onSuccess = { response ->
                    // Update last polled time
                    savedSearchRepository.updateLastPolled(savedSearchId, Clock.System.now())
                    
                    // Record data usage
                    dataUsageTracker.recordUsage(userId, bytesUsed)
                    
                    // Check for new loads (this would involve comparing against previous results)
                    val newLoads = filterNewLoads(response.data, savedSearchId)
                    
                    if (newLoads.isNotEmpty()) {
                        // Schedule digest generation
                        scheduleDigestGeneration(savedSearchId, newLoads)
                        
                        // Send immediate notifications if within alert latency threshold
                        if (shouldSendImmediateAlert(newLoads)) {
                            notificationManager.sendLoadAlert(savedSearch, newLoads)
                        }
                    }
                    
                    // Schedule next poll
                    scheduleNextPoll(savedSearch)
                    
                    Log.i(TAG, "Poll completed successfully. Found ${newLoads.size} new loads")
                    Result.success()
                },
                onFailure = { error ->
                    Log.e(TAG, "Poll failed for saved search: $savedSearchId", error)
                    
                    // Check if we should retry based on error type
                    if (isRetryableError(error)) {
                        Result.retry()
                    } else {
                        Result.failure()
                    }
                }
            )
        } catch (e: Exception) {
            Log.e(TAG, "Unexpected error in SavedSearchPollWorker", e)
            Result.failure()
        }
    }

    private suspend fun filterNewLoads(
        loads: List<NormalizedLoad>,
        savedSearchId: String
    ): List<NormalizedLoad> {
        // Implementation would compare against previously seen loads
        // This could involve storing load IDs and comparing timestamps
        val lastPollTime = savedSearchRepository.getLastPollTime(savedSearchId)
        
        return if (lastPollTime != null) {
            loads.filter { it.postingTime > lastPollTime }
        } else {
            loads // First poll, all loads are "new"
        }
    }

    private fun shouldSendImmediateAlert(loads: List<NormalizedLoad>): Boolean {
        // Send immediate alert if any loads have instant accept capability
        // and were posted within the alert latency threshold (5 minutes)
        val alertThreshold = Clock.System.now().minus(5, DateTimeUnit.MINUTE)
        
        return loads.any { load ->
            load.instantAccept && load.postingTime > alertThreshold
        }
    }

    private fun scheduleDigestGeneration(
        savedSearchId: String,
        newLoads: List<NormalizedLoad>
    ) {
        val digestWorkRequest = DigestGeneratorWorker.createWorkRequest(
            savedSearchId = savedSearchId,
            loadIds = newLoads.map { it.id }
        )
        
        WorkManager.getInstance(applicationContext)
            .enqueueUniqueWork(
                "digest_$savedSearchId",
                ExistingWorkPolicy.REPLACE,
                digestWorkRequest
            )
    }

    private fun scheduleNextPoll(savedSearch: SavedSearchEntity) {
        val nextPollDelay = savedSearch.pollingFrequency.intervalMinutes
        val nextWorkRequest = createWorkRequest(savedSearch, nextPollDelay)
        
        WorkManager.getInstance(applicationContext)
            .enqueueUniqueWork(
                "$WORK_NAME_PREFIX${savedSearch.id}",
                ExistingWorkPolicy.REPLACE,
                nextWorkRequest
            )
    }

    private fun isRetryableError(error: Throwable): Boolean {
        return when (error) {
            is ConnectTimeoutException,
            is SocketTimeoutException,
            is UnknownHostException -> true
            is HttpRequestTimeoutException -> true
            is ClientRequestException -> {
                // Retry on rate limit or server errors
                error.response.status.value in listOf(429) || error.response.status.value >= 500
            }
            else -> false
        }
    }
}
```

### DigestGeneratorWorker

```kotlin
@HiltWorker
class DigestGeneratorWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted workerParams: WorkerParameters,
    private val savedSearchRepository: SavedSearchRepository,
    private val loadRepository: LoadRepository,
    private val notificationManager: NotificationManager,
    private val digestService: DigestService
) : CoroutineWorker(context, workerParams) {

    @AssistedFactory
    interface Factory {
        fun create(context: Context, params: WorkerParameters): DigestGeneratorWorker
    }

    companion object {
        const val KEY_SAVED_SEARCH_ID = "saved_search_id"
        const val KEY_LOAD_IDS = "load_ids"
        const val WORK_NAME_PREFIX = "digest_"
        
        fun createWorkRequest(
            savedSearchId: String,
            loadIds: List<String>
        ): OneTimeWorkRequest {
            val constraints = Constraints.Builder()
                .setRequiredNetworkType(NetworkType.NOT_REQUIRED) // Can work offline
                .build()

            val inputData = Data.Builder()
                .putString(KEY_SAVED_SEARCH_ID, savedSearchId)
                .putStringArray(KEY_LOAD_IDS, loadIds.toTypedArray())
                .build()

            return OneTimeWorkRequestBuilder<DigestGeneratorWorker>()
                .setConstraints(constraints)
                .setInputData(inputData)
                .setInitialDelay(2, TimeUnit.MINUTES) // Small delay to batch multiple updates
                .build()
        }
    }

    override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
        try {
            val savedSearchId = inputData.getString(KEY_SAVED_SEARCH_ID)
                ?: return@withContext Result.failure()
            
            val loadIds = inputData.getStringArray(KEY_LOAD_IDS)?.toList()
                ?: return@withContext Result.failure()

            val savedSearch = savedSearchRepository.getById(savedSearchId)
                ?: return@withContext Result.failure()

            // Get notification settings
            val notificationSettings = Json.decodeFromString<NotificationSettings>(
                savedSearch.notificationSettings
            )

            if (!notificationSettings.digestEnabled) {
                Log.i(TAG, "Digest notifications disabled for saved search: $savedSearchId")
                return@withContext Result.success()
            }

            // Retrieve load details
            val loads = loadRepository.getLoadsByIds(loadIds)
            
            if (loads.isEmpty()) {
                Log.w(TAG, "No loads found for digest generation")
                return@withContext Result.success()
            }

            // Generate digest content
            val digest = digestService.generateDigest(
                savedSearch = savedSearch,
                loads = loads
            )

            // Send digest notification
            notificationManager.sendDigestNotification(
                savedSearch = savedSearch,
                digest = digest
            )

            Log.i(TAG, "Digest generated and sent for ${loads.size} loads")
            Result.success()

        } catch (e: Exception) {
            Log.e(TAG, "Error generating digest", e)
            Result.retry()
        }
    }
}
```

## Scheduling Management

### WorkScheduler Service

```kotlin
@Singleton
class WorkScheduler @Inject constructor(
    private val workManager: WorkManager,
    private val savedSearchRepository: SavedSearchRepository,
    private val quietHoursManager: QuietHoursManager,
    private val dataUsageTracker: DataUsageTracker
) {
    
    fun scheduleAllActiveSavedSearches() {
        CoroutineScope(Dispatchers.IO).launch {
            val activeSearches = savedSearchRepository.getActiveSearches()
            
            activeSearches.forEach { savedSearch ->
                scheduleSavedSearchPolling(savedSearch)
            }
        }
    }
    
    fun scheduleSavedSearchPolling(savedSearch: SavedSearchEntity) {
        val workName = "${SavedSearchPollWorker.WORK_NAME_PREFIX}${savedSearch.id}"
        
        // Cancel existing work
        workManager.cancelUniqueWork(workName)
        
        if (!savedSearch.isActive) {
            return
        }
        
        val initialDelay = calculateInitialDelay(savedSearch)
        val workRequest = SavedSearchPollWorker.createWorkRequest(savedSearch, initialDelay)
        
        workManager.enqueueUniqueWork(
            workName,
            ExistingWorkPolicy.REPLACE,
            workRequest
        )
    }
    
    private fun calculateInitialDelay(savedSearch: SavedSearchEntity): Long {
        val now = Clock.System.now()
        
        // If we're in quiet hours, delay until quiet hours end
        if (quietHoursManager.isInQuietHours()) {
            val nextAllowedTime = quietHoursManager.getNextAllowedExecutionTime()
            return (nextAllowedTime.epochSeconds - now.epochSeconds) / 60 // Convert to minutes
        }
        
        // If next poll time is set, use it
        savedSearch.nextPollAt?.let { nextPoll ->
            val delayMinutes = (nextPoll.epochSeconds - now.epochSeconds) / 60
            return maxOf(0, delayMinutes)
        }
        
        // Otherwise start immediately
        return 0
    }
    
    fun cancelSavedSearchPolling(savedSearchId: String) {
        val workName = "${SavedSearchPollWorker.WORK_NAME_PREFIX}$savedSearchId"
        workManager.cancelUniqueWork(workName)
    }
    
    fun scheduleMaintenanceWork() {
        val constraints = Constraints.Builder()
            .setRequiresBatteryNotLow(true)
            .setRequiresCharging(true) // Only run during charging for maintenance
            .build()
            
        val maintenanceRequest = OneTimeWorkRequestBuilder<MaintenanceWorker>()
            .setConstraints(constraints)
            .setInitialDelay(1, TimeUnit.HOURS) // Wait 1 hour after app start
            .build()
            
        workManager.enqueueUniqueWork(
            "daily_maintenance",
            ExistingWorkPolicy.REPLACE,
            maintenanceRequest
        )
    }
}
```

### Quiet Hours Manager

```kotlin
@Singleton
class QuietHoursManager @Inject constructor(
    private val userPreferencesRepository: UserPreferencesRepository
) {
    
    companion object {
        private const val DEFAULT_QUIET_START_HOUR = 22 // 10:00 PM
        private const val DEFAULT_QUIET_END_HOUR = 6   // 6:00 AM
    }
    
    suspend fun isInQuietHours(): Boolean {
        val preferences = userPreferencesRepository.getQuietHoursSettings()
        
        if (!preferences.enabled) {
            return false
        }
        
        val now = Clock.System.now().toLocalDateTime(TimeZone.currentSystemDefault())
        val currentHour = now.hour
        
        val startHour = preferences.startHour ?: DEFAULT_QUIET_START_HOUR
        val endHour = preferences.endHour ?: DEFAULT_QUIET_END_HOUR
        
        return if (startHour < endHour) {
            // Same day quiet hours (e.g., 14:00 - 16:00)
            currentHour in startHour..endHour
        } else {
            // Overnight quiet hours (e.g., 22:00 - 06:00)
            currentHour >= startHour || currentHour <= endHour
        }
    }
    
    suspend fun getNextAllowedExecutionTime(): Instant {
        val preferences = userPreferencesRepository.getQuietHoursSettings()
        
        if (!preferences.enabled) {
            return Clock.System.now()
        }
        
        val now = Clock.System.now().toLocalDateTime(TimeZone.currentSystemDefault())
        val endHour = preferences.endHour ?: DEFAULT_QUIET_END_HOUR
        
        val nextAllowedDate = if (now.hour >= endHour) {
            // Tomorrow at end hour
            now.date.plus(1, DateTimeUnit.DAY)
        } else {
            // Today at end hour
            now.date
        }
        
        val nextAllowedDateTime = LocalDateTime(
            date = nextAllowedDate,
            time = LocalTime(endHour, 0)
        )
        
        return nextAllowedDateTime.toInstant(TimeZone.currentSystemDefault())
    }
}
```

### Data Usage Tracker

```kotlin
@Singleton
class DataUsageTracker @Inject constructor(
    private val dataUsageRepository: DataUsageRepository,
    private val networkMonitor: NetworkMonitor
) {
    
    suspend fun recordUsage(userId: String, bytesUsed: Long) {
        val today = Clock.System.now().toLocalDateTime(TimeZone.currentSystemDefault()).date
        
        dataUsageRepository.incrementUsage(
            userId = userId,
            date = today,
            bytesDownloaded = bytesUsed,
            apiCalls = 1
        )
        
        // Check if user is approaching limit
        val currentUsage = getCurrentUsage(userId)
        if (currentUsage > DataUsageEntity.WARNING_THRESHOLD_BYTES) {
            // Send warning notification
            notifyApproachingLimit(userId, currentUsage)
        }
    }
    
    suspend fun getCurrentUsage(userId: String): Long {
        val today = Clock.System.now().toLocalDateTime(TimeZone.currentSystemDefault()).date
        return dataUsageRepository.getDailyUsage(userId, today)
    }
    
    suspend fun isOverDailyLimit(userId: String): Boolean {
        return getCurrentUsage(userId) > DataUsageEntity.DAILY_LIMIT_BYTES
    }
    
    suspend fun getRemainingQuota(userId: String): Long {
        val currentUsage = getCurrentUsage(userId)
        return maxOf(0, DataUsageEntity.DAILY_LIMIT_BYTES - currentUsage)
    }
    
    private suspend fun notifyApproachingLimit(userId: String, currentUsage: Long) {
        val percentUsed = (currentUsage * 100) / DataUsageEntity.DAILY_LIMIT_BYTES
        Log.w(TAG, "User $userId has used $percentUsed% of daily data limit")
        
        // Implementation would send notification to user
    }
}
```

## Configuration and Settings

### Notification Settings

```kotlin
@Serializable
data class NotificationSettings(
    val instantAlertEnabled: Boolean = true,
    val digestEnabled: Boolean = true,
    val digestFrequency: DigestFrequency = DigestFrequency.DAILY,
    val quietHoursEnabled: Boolean = true,
    val priorityLoadsOnly: Boolean = false,
    val minimumRate: Double? = null // Only notify for loads above this rate
)

enum class DigestFrequency {
    HOURLY,
    DAILY,
    WEEKLY
}
```

### Work Configuration

```kotlin
data class WorkConfiguration(
    val pollingFrequencies: Map<PollingFrequency, Long> = mapOf(
        PollingFrequency.HIGH to 15L,    // minutes
        PollingFrequency.MEDIUM to 60L,
        PollingFrequency.LOW to 360L
    ),
    val alertLatencyThresholdMinutes: Long = 5L,
    val maxDailyDataUsageBytes: Long = 50 * 1024 * 1024, // 50 MB
    val maxRetryAttempts: Int = 3,
    val baseRetryDelaySeconds: Long = 2L,
    val maxRetryDelaySeconds: Long = 30L,
    val quietHours: QuietHoursConfig = QuietHoursConfig()
)

data class QuietHoursConfig(
    val enabled: Boolean = true,
    val startHour: Int = 22, // 10:00 PM
    val endHour: Int = 6     // 6:00 AM
)
```

## Maintenance and Cleanup

### MaintenanceWorker

```kotlin
@HiltWorker
class MaintenanceWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted workerParams: WorkerParameters,
    private val database: FreightDatabase,
    private val workScheduleRepository: WorkScheduleRepository
) : CoroutineWorker(context, workerParams) {

    @AssistedFactory
    interface Factory {
        fun create(context: Context, params: WorkerParameters): MaintenanceWorker
    }

    override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
        try {
            // Clean up old data usage records (keep 30 days)
            val cutoffDate = Clock.System.now().minus(30, DateTimeUnit.DAY)
                .toLocalDateTime(TimeZone.currentSystemDefault()).date
            
            database.dataUsageDao().deleteOlderThan(cutoffDate)
            
            // Clean up completed work schedules (keep 7 days)
            val workCutoff = Clock.System.now().minus(7, DateTimeUnit.DAY)
            workScheduleRepository.deleteCompletedOlderThan(workCutoff)
            
            // Vacuum database to reclaim space
            database.openHelper.writableDatabase.execSQL("VACUUM")
            
            Log.i(TAG, "Maintenance completed successfully")
            Result.success()
        } catch (e: Exception) {
            Log.e(TAG, "Maintenance failed", e)
            Result.retry()
        }
    }
}
```

## Testing Framework

### WorkManager Testing

```kotlin
@RunWith(AndroidJUnit4::class)
class SavedSearchPollWorkerTest {
    
    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()
    
    private lateinit var workManager: TestWorkManager
    private lateinit var context: Context
    
    @Mock
    private lateinit var savedSearchRepository: SavedSearchRepository
    
    @Mock
    private lateinit var aggregatedLoadService: AggregatedLoadService
    
    @Before
    fun setup() {
        context = ApplicationProvider.getApplicationContext()
        workManager = TestWorkManager.getInstance(context)
    }
    
    @Test
    fun `worker succeeds when saved search returns new loads`() = runTest {
        // Arrange
        val savedSearch = createTestSavedSearch()
        val mockLoads = listOf(createTestNormalizedLoad())
        
        whenever(savedSearchRepository.getById(savedSearch.id))
            .thenReturn(savedSearch)
        
        whenever(aggregatedLoadService.searchLoads(any(), any()))
            .thenReturn(Result.success(AggregatedResponse(mockLoads, 1, emptyList(), 1)))
        
        // Act
        val workRequest = SavedSearchPollWorker.createWorkRequest(savedSearch)
        workManager.enqueue(workRequest)
        
        val testDriver = WorkManagerTestInitHelper.getTestDriver(context)!!
        testDriver.setAllConstraintsMet(workRequest.id)
        
        // Assert
        val workInfo = workManager.getWorkInfoById(workRequest.id).get()
        assertEquals(WorkInfo.State.SUCCEEDED, workInfo.state)
    }
    
    @Test
    fun `worker respects quiet hours`() = runTest {
        // Test implementation for quiet hours behavior
    }
    
    @Test
    fun `worker handles rate limit errors with exponential backoff`() = runTest {
        // Test implementation for rate limiting behavior
    }
    
    private fun createTestSavedSearch(): SavedSearchEntity {
        return SavedSearchEntity(
            id = "test-search-1",
            userId = "test-user",
            searchName = "Test Search",
            searchCriteria = Json.encodeToString(LoadSearchRequest()),
            pollingFrequency = PollingFrequency.HIGH,
            notificationSettings = Json.encodeToString(NotificationSettings())
        )
    }
    
    private fun createTestNormalizedLoad(): NormalizedLoad {
        return MockDataFactory.createSampleLoad("TEST_PROVIDER")
    }
}
```

### Integration Testing

```kotlin
@RunWith(AndroidJUnit4::class)
class WorkSchedulerIntegrationTest {
    
    @get:Rule
    val hiltRule = HiltAndroidRule(this)
    
    @Inject
    lateinit var workScheduler: WorkScheduler
    
    @Inject
    lateinit var savedSearchRepository: SavedSearchRepository
    
    @Before
    fun init() {
        hiltRule.inject()
    }
    
    @Test
    fun `scheduling all saved searches creates work requests`() = runTest {
        // Create test saved searches
        val savedSearches = listOf(
            createTestSavedSearch(pollingFrequency = PollingFrequency.HIGH),
            createTestSavedSearch(pollingFrequency = PollingFrequency.MEDIUM)
        )
        
        savedSearches.forEach {
            savedSearchRepository.insert(it)
        }
        
        // Schedule all searches
        workScheduler.scheduleAllActiveSavedSearches()
        
        // Verify work requests were created
        val workInfos = WorkManager.getInstance(ApplicationProvider.getApplicationContext())
            .getWorkInfosByTag("SavedSearchPollWorker")
            .get()
        
        assertEquals(2, workInfos.size)
    }
}
```

## Performance Monitoring

### Work Metrics Collection

```kotlin
@Singleton
class WorkMetricsCollector @Inject constructor(
    private val analyticsManager: AnalyticsManager
) {
    
    fun recordWorkStart(workType: WorkType, savedSearchId: String? = null) {
        analyticsManager.trackEvent("work_started") {
            put("work_type", workType.name)
            savedSearchId?.let { put("saved_search_id", it) }
            put("timestamp", Clock.System.now().epochSeconds)
        }
    }
    
    fun recordWorkCompletion(
        workType: WorkType,
        duration: Duration,
        success: Boolean,
        itemsProcessed: Int = 0
    ) {
        analyticsManager.trackEvent("work_completed") {
            put("work_type", workType.name)
            put("duration_ms", duration.inWholeMilliseconds)
            put("success", success)
            put("items_processed", itemsProcessed)
        }
    }
    
    fun recordDataUsage(userId: String, bytes: Long, apiCalls: Int) {
        analyticsManager.trackEvent("data_usage_recorded") {
            put("user_id_hash", userId.hashCode()) // Hash for privacy
            put("bytes", bytes)
            put("api_calls", apiCalls)
            put("date", Clock.System.now().toLocalDateTime(TimeZone.currentSystemDefault()).date.toString())
        }
    }
}
```

## Configuration Management

### Application Configuration

```kotlin
@Singleton
class WorkManagerConfiguration @Inject constructor(
    private val context: Context,
    private val userPreferencesRepository: UserPreferencesRepository
) {
    
    fun configureWorkManager(): Configuration {
        return Configuration.Builder()
            .setMinimumLoggingLevel(if (BuildConfig.DEBUG) Log.DEBUG else Log.INFO)
            .setWorkerFactory(HiltWorkerFactory())
            .setMaxSchedulerLimit(50) // Limit concurrent work
            .build()
    }
    
    suspend fun getPollingFrequency(userId: String): PollingFrequency {
        val preferences = userPreferencesRepository.getUserPreferences(userId)
        return preferences.defaultPollingFrequency ?: PollingFrequency.MEDIUM
    }
    
    suspend fun getDataUsageLimit(userId: String): Long {
        val preferences = userPreferencesRepository.getUserPreferences(userId)
        return preferences.dailyDataLimitBytes ?: DataUsageEntity.DAILY_LIMIT_BYTES
    }
}
```

---

*Background Scheduling Specification v1.0 - Created 2025-09-14*
*Classification: Internal Use - System Architecture*