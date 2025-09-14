# Provider-Agnostic Integration Schemas

## Overview

This document defines the normalized data schemas and adapter patterns for integrating multiple freight load board providers into the Frieght Agent application. The design ensures provider independence, data consistency, and maintainable API integrations.

## Normalized Data Schemas

### Normalized Load Schema

```json
{
  "id": "string",
  "origin": {
    "lat": "number",
    "lon": "number", 
    "address": "string"
  },
  "destination": {
    "lat": "number",
    "lon": "number",
    "address": "string"
  },
  "pickup_date": "string (ISO 8601)",
  "delivery_date": "string (ISO 8601)",
  "equipment_type": "string",
  "weight": "number",
  "length": "number",
  "rate_info": {
    "amount": "number",
    "currency": "string",
    "rpm": "number"
  },
  "deadhead_miles": "number",
  "broker": {
    "id": "string",
    "name": "string",
    "contact": "string"
  },
  "posting_time": "string (ISO 8601)",
  "instant_accept": "boolean",
  "entitlement_flags": ["string"]
}
```

### Normalized Broker Schema

```json
{
  "id": "string",
  "name": "string",
  "rating": "number",
  "contact_channels": ["string"],
  "terms_url": "string",
  "is_approved": "boolean"
}
```

## Kotlin Data Models

### Load Data Model

```kotlin
@Serializable
data class NormalizedLoad(
    val id: String,
    val origin: Location,
    val destination: Location,
    @SerialName("pickup_date")
    val pickupDate: Instant,
    @SerialName("delivery_date")
    val deliveryDate: Instant,
    @SerialName("equipment_type")
    val equipmentType: String,
    val weight: Double,
    val length: Double,
    @SerialName("rate_info")
    val rateInfo: RateInfo,
    @SerialName("deadhead_miles")
    val deadheadMiles: Double,
    val broker: BrokerSummary,
    @SerialName("posting_time")
    val postingTime: Instant,
    @SerialName("instant_accept")
    val instantAccept: Boolean,
    @SerialName("entitlement_flags")
    val entitlementFlags: List<String>
)

@Serializable
data class Location(
    val lat: Double,
    val lon: Double,
    val address: String
)

@Serializable
data class RateInfo(
    val amount: Double,
    val currency: String,
    val rpm: Double // Rate per mile
)

@Serializable
data class BrokerSummary(
    val id: String,
    val name: String,
    val contact: String
)
```

### Broker Data Model

```kotlin
@Serializable
data class NormalizedBroker(
    val id: String,
    val name: String,
    val rating: Double,
    @SerialName("contact_channels")
    val contactChannels: List<String>,
    @SerialName("terms_url")
    val termsUrl: String?,
    @SerialName("is_approved")
    val isApproved: Boolean
)
```

## Adapter Pattern Implementation

### Base Provider Interface

```kotlin
interface LoadProvider {
    val providerId: String
    val displayName: String
    val baseUrl: String
    
    suspend fun getLoads(
        request: LoadSearchRequest,
        pagination: PaginationParams
    ): Result<PagedResponse<NormalizedLoad>>
    
    suspend fun getBrokers(
        pagination: PaginationParams
    ): Result<PagedResponse<NormalizedBroker>>
    
    suspend fun acceptLoad(loadId: String): Result<LoadAcceptanceResponse>
    
    fun mapToNormalizedLoad(providerData: Any): NormalizedLoad
    fun mapToNormalizedBroker(providerData: Any): NormalizedBroker
}
```

### Provider-Specific Adapters

#### Sample Provider 1 Adapter

```kotlin
class SampleProvider1Adapter @Inject constructor(
    private val httpClient: HttpClient,
    private val rateLimiter: RateLimiter
) : LoadProvider {
    
    override val providerId = "PROVIDER_SAMPLE_1"
    override val displayName = "Sample Load Board 1"
    override val baseUrl = "https://api.sampleloadboard1.com/v2"
    
    override suspend fun getLoads(
        request: LoadSearchRequest,
        pagination: PaginationParams
    ): Result<PagedResponse<NormalizedLoad>> {
        return rateLimiter.execute {
            try {
                val response = httpClient.get("$baseUrl/loads") {
                    parameter("limit", pagination.limit)
                    parameter("offset", pagination.offset)
                    parameter("origin_radius", request.originRadius)
                    parameter("pickup_start", request.pickupDateStart?.toString())
                    parameter("pickup_end", request.pickupDateEnd?.toString())
                }
                
                val providerResponse = response.body<SampleProvider1Response>()
                val normalizedLoads = providerResponse.loads.map { mapToNormalizedLoad(it) }
                
                Result.success(
                    PagedResponse(
                        data = normalizedLoads,
                        pagination = PaginationInfo(
                            currentPage = pagination.page,
                            totalPages = providerResponse.totalPages,
                            totalItems = providerResponse.totalCount,
                            hasNext = providerResponse.hasNextPage
                        )
                    )
                )
            } catch (e: Exception) {
                Result.failure(e)
            }
        }
    }
    
    override fun mapToNormalizedLoad(providerData: Any): NormalizedLoad {
        val data = providerData as SampleProvider1Load
        
        return NormalizedLoad(
            id = "${providerId}_${data.loadId}",
            origin = Location(
                lat = data.pickupLocation.latitude,
                lon = data.pickupLocation.longitude,
                address = "${data.pickupLocation.city}, ${data.pickupLocation.state}"
            ),
            destination = Location(
                lat = data.deliveryLocation.latitude,
                lon = data.deliveryLocation.longitude,
                address = "${data.deliveryLocation.city}, ${data.deliveryLocation.state}"
            ),
            pickupDate = Instant.parse(data.pickupDateTime),
            deliveryDate = Instant.parse(data.deliveryDateTime),
            equipmentType = mapEquipmentType(data.trailerType),
            weight = data.weightLbs.toDouble(),
            length = data.lengthFeet.toDouble(),
            rateInfo = RateInfo(
                amount = data.rateAmount,
                currency = "USD",
                rpm = data.rateAmount / data.totalMiles
            ),
            deadheadMiles = data.deadheadMiles.toDouble(),
            broker = BrokerSummary(
                id = "${providerId}_broker_${data.broker.companyId}",
                name = data.broker.companyName,
                contact = data.broker.contactPhone
            ),
            postingTime = Instant.parse(data.postedAt),
            instantAccept = data.features.contains("INSTANT_BOOK"),
            entitlementFlags = mapEntitlementFlags(data.features)
        )
    }
    
    private fun mapEquipmentType(trailerType: String): String {
        return when (trailerType.uppercase()) {
            "VAN", "DRY_VAN" -> "Van"
            "REEFER", "REFRIGERATED" -> "Reefer"
            "FLATBED", "FLAT" -> "Flatbed"
            "STEP_DECK", "STEPDECK" -> "Step Deck"
            "LOWBOY" -> "Lowboy"
            else -> trailerType
        }
    }
    
    private fun mapEntitlementFlags(features: List<String>): List<String> {
        val flags = mutableListOf<String>()
        
        if (features.contains("INSTANT_BOOK")) {
            flags.add("instant_accept")
        }
        if (features.contains("RATE_ANALYSIS")) {
            flags.add("rate_intelligence")
        }
        
        return flags
    }
}

// Provider 1 specific data models
@Serializable
data class SampleProvider1Response(
    val loads: List<SampleProvider1Load>,
    val totalCount: Int,
    val totalPages: Int,
    val hasNextPage: Boolean
)

@Serializable
data class SampleProvider1Load(
    val loadId: String,
    val pickupLocation: SampleProvider1Location,
    val deliveryLocation: SampleProvider1Location,
    val pickupDateTime: String,
    val deliveryDateTime: String,
    val trailerType: String,
    val weightLbs: Int,
    val lengthFeet: Int,
    val rateAmount: Double,
    val totalMiles: Double,
    val deadheadMiles: Int,
    val broker: SampleProvider1Broker,
    val postedAt: String,
    val features: List<String>
)

@Serializable
data class SampleProvider1Location(
    val latitude: Double,
    val longitude: Double,
    val city: String,
    val state: String,
    val zipCode: String
)

@Serializable
data class SampleProvider1Broker(
    val companyId: String,
    val companyName: String,
    val contactPhone: String,
    val mcNumber: String
)
```

#### Sample Provider 2 Adapter

```kotlin
class SampleProvider2Adapter @Inject constructor(
    private val httpClient: HttpClient,
    private val rateLimiter: RateLimiter
) : LoadProvider {
    
    override val providerId = "PROVIDER_SAMPLE_2"
    override val displayName = "Sample Load Board 2"
    override val baseUrl = "https://api.loadboard2.com/api/v1"
    
    override suspend fun getLoads(
        request: LoadSearchRequest,
        pagination: PaginationParams
    ): Result<PagedResponse<NormalizedLoad>> {
        return rateLimiter.execute {
            try {
                val response = httpClient.get("$baseUrl/freight-loads") {
                    parameter("page", pagination.page)
                    parameter("per_page", pagination.limit)
                    parameter("origin_lat", request.originLat)
                    parameter("origin_lng", request.originLon)
                    parameter("radius_miles", request.originRadius)
                    parameter("earliest_pickup", request.pickupDateStart?.toString())
                    parameter("latest_delivery", request.pickupDateEnd?.toString())
                }
                
                val providerResponse = response.body<SampleProvider2Response>()
                val normalizedLoads = providerResponse.results.map { mapToNormalizedLoad(it) }
                
                Result.success(
                    PagedResponse(
                        data = normalizedLoads,
                        pagination = PaginationInfo(
                            currentPage = providerResponse.page,
                            totalPages = providerResponse.totalPages,
                            totalItems = providerResponse.count,
                            hasNext = providerResponse.next != null
                        )
                    )
                )
            } catch (e: Exception) {
                Result.failure(e)
            }
        }
    }
    
    override fun mapToNormalizedLoad(providerData: Any): NormalizedLoad {
        val data = providerData as SampleProvider2Load
        
        return NormalizedLoad(
            id = "${providerId}_${data.uuid}",
            origin = Location(
                lat = data.origin.coordinates[1], // [lon, lat] format
                lon = data.origin.coordinates[0],
                address = data.origin.fullAddress
            ),
            destination = Location(
                lat = data.destination.coordinates[1],
                lon = data.destination.coordinates[0], 
                address = data.destination.fullAddress
            ),
            pickupDate = Instant.ofEpochSecond(data.pickupTimestamp),
            deliveryDate = Instant.ofEpochSecond(data.deliveryTimestamp),
            equipmentType = data.equipment.type,
            weight = data.cargo.weight,
            length = data.cargo.dimensions.length,
            rateInfo = RateInfo(
                amount = data.payment.total,
                currency = data.payment.currency,
                rpm = data.payment.total / data.route.totalMiles
            ),
            deadheadMiles = data.route.deadheadMiles,
            broker = BrokerSummary(
                id = "${providerId}_${data.shipper.id}",
                name = data.shipper.companyName,
                contact = data.shipper.primaryContact.phone
            ),
            postingTime = Instant.ofEpochSecond(data.createdAt),
            instantAccept = data.bookingOptions.instantBook,
            entitlementFlags = buildEntitlementFlags(data)
        )
    }
    
    private fun buildEntitlementFlags(data: SampleProvider2Load): List<String> {
        val flags = mutableListOf<String>()
        
        if (data.bookingOptions.instantBook) {
            flags.add("instant_accept")
        }
        if (data.analytics?.rateAnalysis == true) {
            flags.add("rate_intelligence")
        }
        
        return flags
    }
}

// Provider 2 specific data models
@Serializable
data class SampleProvider2Response(
    val results: List<SampleProvider2Load>,
    val count: Int,
    val page: Int,
    val totalPages: Int,
    val next: String?
)

@Serializable
data class SampleProvider2Load(
    val uuid: String,
    val origin: SampleProvider2Coordinates,
    val destination: SampleProvider2Coordinates,
    val pickupTimestamp: Long,
    val deliveryTimestamp: Long,
    val equipment: SampleProvider2Equipment,
    val cargo: SampleProvider2Cargo,
    val payment: SampleProvider2Payment,
    val route: SampleProvider2Route,
    val shipper: SampleProvider2Shipper,
    val createdAt: Long,
    val bookingOptions: SampleProvider2BookingOptions,
    val analytics: SampleProvider2Analytics?
)

@Serializable
data class SampleProvider2Coordinates(
    val coordinates: List<Double>, // [lon, lat]
    val fullAddress: String
)

@Serializable
data class SampleProvider2Equipment(
    val type: String,
    val length: Double
)

@Serializable
data class SampleProvider2Cargo(
    val weight: Double,
    val dimensions: SampleProvider2Dimensions
)

@Serializable
data class SampleProvider2Dimensions(
    val length: Double,
    val width: Double,
    val height: Double
)

@Serializable
data class SampleProvider2Payment(
    val total: Double,
    val currency: String
)

@Serializable
data class SampleProvider2Route(
    val totalMiles: Double,
    val deadheadMiles: Double
)

@Serializable
data class SampleProvider2Shipper(
    val id: String,
    val companyName: String,
    val primaryContact: SampleProvider2Contact
)

@Serializable
data class SampleProvider2Contact(
    val name: String,
    val phone: String,
    val email: String
)

@Serializable
data class SampleProvider2BookingOptions(
    val instantBook: Boolean,
    val negotiable: Boolean
)

@Serializable
data class SampleProvider2Analytics(
    val rateAnalysis: Boolean,
    val marketInsights: Boolean
)
```

## Provider Registry and Factory

### Provider Registry

```kotlin
@Singleton
class ProviderRegistry @Inject constructor(
    private val sampleProvider1: SampleProvider1Adapter,
    private val sampleProvider2: SampleProvider2Adapter
) {
    private val providers = mapOf(
        "PROVIDER_SAMPLE_1" to sampleProvider1,
        "PROVIDER_SAMPLE_2" to sampleProvider2
    )
    
    fun getProvider(providerId: String): LoadProvider? {
        return providers[providerId]
    }
    
    fun getAllProviders(): List<LoadProvider> {
        return providers.values.toList()
    }
    
    fun getEnabledProviders(): List<LoadProvider> {
        // In real implementation, check user entitlements and provider status
        return getAllProviders()
    }
}
```

### Aggregated Load Service

```kotlin
@Singleton
class AggregatedLoadService @Inject constructor(
    private val providerRegistry: ProviderRegistry,
    private val dispatcher: CoroutineDispatcher = Dispatchers.IO
) {
    
    suspend fun searchLoads(
        request: LoadSearchRequest,
        pagination: PaginationParams = PaginationParams()
    ): Result<AggregatedResponse<NormalizedLoad>> = withContext(dispatcher) {
        
        val enabledProviders = providerRegistry.getEnabledProviders()
        
        // Execute searches in parallel across all providers
        val providerResults = enabledProviders.map { provider ->
            async {
                try {
                    provider.getLoads(request, pagination)
                } catch (e: Exception) {
                    Result.failure(e)
                }
            }
        }.awaitAll()
        
        // Aggregate results
        val successfulResults = providerResults.mapNotNull { it.getOrNull() }
        val failures = providerResults.mapNotNull { 
            it.exceptionOrNull()?.let { error -> 
                ProviderError(error.message ?: "Unknown error", error)
            }
        }
        
        val aggregatedLoads = successfulResults
            .flatMap { it.data }
            .sortedBy { it.postingTime }
        
        Result.success(
            AggregatedResponse(
                data = aggregatedLoads,
                providerResults = successfulResults.size,
                providerErrors = failures,
                totalProviders = enabledProviders.size
            )
        )
    }
}

data class AggregatedResponse<T>(
    val data: List<T>,
    val providerResults: Int,
    val providerErrors: List<ProviderError>,
    val totalProviders: Int
)

data class ProviderError(
    val message: String,
    val cause: Throwable
)
```

## Rate Limiting and Pagination

### Rate Limiter Implementation

```kotlin
interface RateLimiter {
    suspend fun <T> execute(operation: suspend () -> T): T
}

@Singleton
class TokenBucketRateLimiter @Inject constructor() : RateLimiter {
    private val buckets = mutableMapOf<String, TokenBucket>()
    
    override suspend fun <T> execute(operation: suspend () -> T): T {
        val providerId = getCurrentProviderId() // Implementation specific
        val bucket = buckets.getOrPut(providerId) {
            TokenBucket(
                capacity = getProviderRateLimit(providerId),
                refillRate = getProviderRefillRate(providerId)
            )
        }
        
        bucket.acquire()
        return operation()
    }
    
    private fun getCurrentProviderId(): String {
        // Implementation to identify current provider context
        return Thread.currentThread().name.substringAfter("provider-")
    }
    
    private fun getProviderRateLimit(providerId: String): Int {
        return when (providerId) {
            "PROVIDER_SAMPLE_1" -> 100 // 100 requests per minute
            "PROVIDER_SAMPLE_2" -> 60  // 60 requests per minute
            else -> 30 // Conservative default
        }
    }
    
    private fun getProviderRefillRate(providerId: String): Duration {
        return when (providerId) {
            "PROVIDER_SAMPLE_1" -> Duration.ofSeconds(1) // Refill every second
            "PROVIDER_SAMPLE_2" -> Duration.ofSeconds(1)
            else -> Duration.ofSeconds(2)
        }
    }
}

class TokenBucket(
    private val capacity: Int,
    private val refillRate: Duration
) {
    private var tokens = capacity
    private var lastRefill = System.currentTimeMillis()
    
    suspend fun acquire() {
        refill()
        
        while (tokens <= 0) {
            delay(100) // Wait 100ms before checking again
            refill()
        }
        
        tokens--
    }
    
    private fun refill() {
        val now = System.currentTimeMillis()
        val timePassed = now - lastRefill
        val tokensToAdd = (timePassed / refillRate.toMillis()).toInt()
        
        if (tokensToAdd > 0) {
            tokens = minOf(capacity, tokens + tokensToAdd)
            lastRefill = now
        }
    }
}
```

### Exponential Backoff Strategy

```kotlin
@Singleton
class ExponentialBackoffStrategy @Inject constructor() {
    
    suspend fun <T> executeWithRetry(
        maxRetries: Int = 3,
        initialDelay: Duration = Duration.ofMillis(500),
        maxDelay: Duration = Duration.ofSeconds(30),
        backoffMultiplier: Double = 2.0,
        operation: suspend () -> T
    ): Result<T> {
        
        var currentDelay = initialDelay
        var lastException: Exception? = null
        
        repeat(maxRetries + 1) { attempt ->
            try {
                return Result.success(operation())
            } catch (e: Exception) {
                lastException = e
                
                if (attempt < maxRetries) {
                    if (isRetryable(e)) {
                        delay(currentDelay.toMillis())
                        currentDelay = Duration.ofMillis(
                            minOf(
                                (currentDelay.toMillis() * backoffMultiplier).toLong(),
                                maxDelay.toMillis()
                            )
                        )
                    } else {
                        // Non-retryable error, fail immediately
                        break
                    }
                }
            }
        }
        
        return Result.failure(lastException ?: Exception("Unknown error"))
    }
    
    private fun isRetryable(exception: Exception): Boolean {
        return when (exception) {
            is ConnectTimeoutException,
            is SocketTimeoutException,
            is UnknownHostException -> true
            is HttpRequestTimeoutException -> true
            is ClientRequestException -> {
                // Retry on 408, 429, and 5xx errors
                exception.response.status.value in listOf(408, 429) ||
                exception.response.status.value >= 500
            }
            else -> false
        }
    }
}
```

### Pagination Implementation

```kotlin
data class PaginationParams(
    val page: Int = 1,
    val limit: Int = 20,
    val offset: Int = (page - 1) * limit
) {
    companion object {
        const val MAX_LIMIT = 100
        const val DEFAULT_LIMIT = 20
    }
    
    fun validate(): PaginationParams {
        return copy(
            page = maxOf(1, page),
            limit = minOf(MAX_LIMIT, maxOf(1, limit))
        )
    }
    
    fun next(): PaginationParams = copy(page = page + 1)
    fun previous(): PaginationParams = copy(page = maxOf(1, page - 1))
}

data class PagedResponse<T>(
    val data: List<T>,
    val pagination: PaginationInfo
)

data class PaginationInfo(
    val currentPage: Int,
    val totalPages: Int,
    val totalItems: Int,
    val hasNext: Boolean,
    val hasPrevious: Boolean = currentPage > 1
)
```

## Contract Tests and JSON Fixtures

### Contract Test Framework

```kotlin
@RunWith(JUnit4::class)
abstract class ProviderContractTest<T : LoadProvider> {
    
    abstract fun createProvider(): T
    abstract fun getTestFixtures(): TestFixtures
    
    @Test
    fun `provider returns normalized loads with required fields`() = runTest {
        val provider = createProvider()
        val fixtures = getTestFixtures()
        
        // Mock HTTP responses with fixtures
        mockHttpResponse(fixtures.loadSearchResponse)
        
        val request = LoadSearchRequest(
            originLat = 40.7128,
            originLon = -74.0060,
            originRadius = 100
        )
        
        val result = provider.getLoads(request, PaginationParams())
        
        assertTrue(result.isSuccess)
        val response = result.getOrThrow()
        
        response.data.forEach { load ->
            // Validate required fields
            assertNotNull(load.id)
            assertNotNull(load.origin.address)
            assertNotNull(load.destination.address)
            assertTrue(load.origin.lat >= -90 && load.origin.lat <= 90)
            assertTrue(load.origin.lon >= -180 && load.origin.lon <= 180)
            assertTrue(load.rateInfo.amount > 0)
            assertTrue(load.weight >= 0)
            assertTrue(load.length >= 0)
            assertNotNull(load.equipmentType)
            assertNotNull(load.broker.name)
        }
    }
    
    @Test
    fun `provider handles pagination correctly`() = runTest {
        val provider = createProvider()
        val fixtures = getTestFixtures()
        
        mockHttpResponse(fixtures.paginatedResponse)
        
        val result = provider.getLoads(
            LoadSearchRequest(),
            PaginationParams(page = 2, limit = 10)
        )
        
        assertTrue(result.isSuccess)
        val response = result.getOrThrow()
        
        assertEquals(2, response.pagination.currentPage)
        assertTrue(response.pagination.totalItems > 10)
    }
    
    @Test
    fun `provider maps entitlement flags correctly`() = runTest {
        val provider = createProvider()
        val fixtures = getTestFixtures()
        
        mockHttpResponse(fixtures.entitledLoadResponse)
        
        val result = provider.getLoads(LoadSearchRequest(), PaginationParams())
        val load = result.getOrThrow().data.first()
        
        assertTrue(load.instantAccept)
        assertTrue(load.entitlementFlags.contains("instant_accept"))
        assertTrue(load.entitlementFlags.contains("rate_intelligence"))
    }
}
```

### Sample Provider 1 Contract Tests

```kotlin
class SampleProvider1ContractTest : ProviderContractTest<SampleProvider1Adapter>() {
    
    @Mock
    private lateinit var httpClient: HttpClient
    
    @Mock 
    private lateinit var rateLimiter: RateLimiter
    
    override fun createProvider(): SampleProvider1Adapter {
        return SampleProvider1Adapter(httpClient, rateLimiter)
    }
    
    override fun getTestFixtures(): TestFixtures {
        return TestFixtures(
            loadSearchResponse = loadJsonFixture("provider1_loads_response.json"),
            paginatedResponse = loadJsonFixture("provider1_paginated_response.json"),
            entitledLoadResponse = loadJsonFixture("provider1_entitled_load.json")
        )
    }
}
```

### JSON Test Fixtures

#### Provider 1 Load Response Fixture

```json
// provider1_loads_response.json
{
  "loads": [
    {
      "loadId": "P1-LOAD-12345",
      "pickupLocation": {
        "latitude": 40.7128,
        "longitude": -74.0060,
        "city": "New York",
        "state": "NY",
        "zipCode": "10001"
      },
      "deliveryLocation": {
        "latitude": 34.0522,
        "longitude": -118.2437,
        "city": "Los Angeles", 
        "state": "CA",
        "zipCode": "90001"
      },
      "pickupDateTime": "2024-01-15T08:00:00Z",
      "deliveryDateTime": "2024-01-18T17:00:00Z",
      "trailerType": "DRY_VAN",
      "weightLbs": 35000,
      "lengthFeet": 48,
      "rateAmount": 4200.00,
      "totalMiles": 2800,
      "deadheadMiles": 50,
      "broker": {
        "companyId": "BROKER123",
        "companyName": "Reliable Freight Co",
        "contactPhone": "+1-555-0123",
        "mcNumber": "MC-123456"
      },
      "postedAt": "2024-01-10T14:30:00Z",
      "features": ["INSTANT_BOOK", "RATE_ANALYSIS"]
    }
  ],
  "totalCount": 150,
  "totalPages": 8,
  "hasNextPage": true
}
```

#### Provider 2 Load Response Fixture

```json
// provider2_loads_response.json
{
  "results": [
    {
      "uuid": "p2-uuid-789012",
      "origin": {
        "coordinates": [-74.0060, 40.7128],
        "fullAddress": "New York, NY 10001"
      },
      "destination": {
        "coordinates": [-118.2437, 34.0522],
        "fullAddress": "Los Angeles, CA 90001"
      },
      "pickupTimestamp": 1705305600,
      "deliveryTimestamp": 1705564800,
      "equipment": {
        "type": "Van",
        "length": 48.0
      },
      "cargo": {
        "weight": 35000.0,
        "dimensions": {
          "length": 48.0,
          "width": 8.5,
          "height": 9.0
        }
      },
      "payment": {
        "total": 4200.00,
        "currency": "USD"
      },
      "route": {
        "totalMiles": 2800.0,
        "deadheadMiles": 50.0
      },
      "shipper": {
        "id": "shipper-456",
        "companyName": "Reliable Freight Co",
        "primaryContact": {
          "name": "John Smith",
          "phone": "+1-555-0123",
          "email": "john@reliablefreight.com"
        }
      },
      "createdAt": 1704897000,
      "bookingOptions": {
        "instantBook": true,
        "negotiable": false
      },
      "analytics": {
        "rateAnalysis": true,
        "marketInsights": true
      }
    }
  ],
  "count": 200,
  "page": 1,
  "totalPages": 10,
  "next": "https://api.loadboard2.com/api/v1/freight-loads?page=2"
}
```

### Integration Test Suite

```kotlin
@RunWith(AndroidJUnit4::class)
class ProviderIntegrationTest {
    
    @Inject
    lateinit var aggregatedLoadService: AggregatedLoadService
    
    @Inject 
    lateinit var providerRegistry: ProviderRegistry
    
    @Test
    fun `aggregated service returns loads from multiple providers`() = runTest {
        val request = LoadSearchRequest(
            originLat = 40.7128,
            originLon = -74.0060,
            originRadius = 100,
            pickupDateStart = Instant.now(),
            pickupDateEnd = Instant.now().plus(7, ChronoUnit.DAYS)
        )
        
        val result = aggregatedLoadService.searchLoads(request)
        
        assertTrue(result.isSuccess)
        val response = result.getOrThrow()
        
        // Verify loads from multiple providers
        val providerIds = response.data.map { it.id.substringBefore("_") }.distinct()
        assertTrue(providerIds.size > 1)
        
        // Verify load quality
        response.data.forEach { load ->
            validateLoadData(load)
        }
    }
    
    @Test
    fun `service handles provider failures gracefully`() = runTest {
        // Mock one provider to fail
        mockProviderFailure("PROVIDER_SAMPLE_1")
        
        val result = aggregatedLoadService.searchLoads(LoadSearchRequest())
        
        assertTrue(result.isSuccess)
        val response = result.getOrThrow()
        
        // Should still return results from working providers
        assertTrue(response.data.isNotEmpty())
        assertTrue(response.providerErrors.isNotEmpty())
        assertEquals(1, response.providerResults)
        assertEquals(2, response.totalProviders)
    }
    
    private fun validateLoadData(load: NormalizedLoad) {
        assertNotNull(load.id)
        assertTrue(load.origin.lat >= -90 && load.origin.lat <= 90)
        assertTrue(load.origin.lon >= -180 && load.origin.lon <= 180)
        assertTrue(load.destination.lat >= -90 && load.destination.lat <= 90)
        assertTrue(load.destination.lon >= -180 && load.destination.lon <= 180)
        assertNotNull(load.origin.address)
        assertNotNull(load.destination.address)
        assertTrue(load.rateInfo.amount > 0)
        assertTrue(load.weight >= 0)
        assertTrue(load.length >= 0)
        assertNotNull(load.equipmentType)
        assertNotNull(load.broker.name)
        assertNotNull(load.broker.contact)
    }
}
```

### Mock Data Factory

```kotlin
object MockDataFactory {
    
    fun createSampleLoad(providerId: String = "TEST_PROVIDER"): NormalizedLoad {
        return NormalizedLoad(
            id = "${providerId}_LOAD_${UUID.randomUUID()}",
            origin = Location(
                lat = 40.7128,
                lon = -74.0060,
                address = "New York, NY 10001"
            ),
            destination = Location(
                lat = 34.0522,
                lon = -118.2437,
                address = "Los Angeles, CA 90001"
            ),
            pickupDate = Instant.now().plus(1, ChronoUnit.DAYS),
            deliveryDate = Instant.now().plus(4, ChronoUnit.DAYS),
            equipmentType = "Van",
            weight = 35000.0,
            length = 48.0,
            rateInfo = RateInfo(
                amount = 4200.0,
                currency = "USD",
                rpm = 1.5
            ),
            deadheadMiles = 50.0,
            broker = BrokerSummary(
                id = "${providerId}_BROKER_123",
                name = "Test Freight Co",
                contact = "+1-555-0123"
            ),
            postingTime = Instant.now().minus(2, ChronoUnit.HOURS),
            instantAccept = true,
            entitlementFlags = listOf("instant_accept", "rate_intelligence")
        )
    }
    
    fun createSampleBroker(providerId: String = "TEST_PROVIDER"): NormalizedBroker {
        return NormalizedBroker(
            id = "${providerId}_BROKER_${UUID.randomUUID()}",
            name = "Test Freight Company",
            rating = 4.2,
            contactChannels = listOf("phone", "email", "app"),
            termsUrl = "https://testfreight.com/terms",
            isApproved = true
        )
    }
}
```

## Configuration and Environment Management

### Provider Configuration

```kotlin
@Serializable
data class ProviderConfiguration(
    val providerId: String,
    val displayName: String,
    val baseUrl: String,
    val apiKey: String?,
    val rateLimit: RateLimitConfig,
    val retryConfig: RetryConfig,
    val isEnabled: Boolean,
    val entitlements: List<String>
)

@Serializable
data class RateLimitConfig(
    val requestsPerMinute: Int,
    val burstCapacity: Int
)

@Serializable
data class RetryConfig(
    val maxRetries: Int,
    val initialDelayMs: Long,
    val maxDelayMs: Long,
    val backoffMultiplier: Double
)

@ConfigurationProperties("providers")
@Component
class ProviderConfigurationProperties {
    val configurations: Map<String, ProviderConfiguration> = mapOf(
        "PROVIDER_SAMPLE_1" to ProviderConfiguration(
            providerId = "PROVIDER_SAMPLE_1",
            displayName = "Sample Load Board 1", 
            baseUrl = "https://api.sampleloadboard1.com/v2",
            apiKey = null, // Retrieved from secure storage
            rateLimit = RateLimitConfig(
                requestsPerMinute = 100,
                burstCapacity = 20
            ),
            retryConfig = RetryConfig(
                maxRetries = 3,
                initialDelayMs = 500,
                maxDelayMs = 30000,
                backoffMultiplier = 2.0
            ),
            isEnabled = true,
            entitlements = listOf("instant_accept", "rate_intelligence")
        ),
        "PROVIDER_SAMPLE_2" to ProviderConfiguration(
            providerId = "PROVIDER_SAMPLE_2",
            displayName = "Sample Load Board 2",
            baseUrl = "https://api.loadboard2.com/api/v1", 
            apiKey = null,
            rateLimit = RateLimitConfig(
                requestsPerMinute = 60,
                burstCapacity = 15
            ),
            retryConfig = RetryConfig(
                maxRetries = 3,
                initialDelayMs = 1000,
                maxDelayMs = 45000,
                backoffMultiplier = 1.5
            ),
            isEnabled = true,
            entitlements = listOf("instant_accept", "rate_intelligence")
        )
    )
}
```

---

*Provider Integration Schemas v1.0 - Created 2025-09-14*
*Classification: Internal Use - Integration Specifications*