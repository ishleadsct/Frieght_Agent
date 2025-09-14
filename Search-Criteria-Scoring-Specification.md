# Search Criteria and Scoring Specification

## Overview

This document defines the comprehensive search criteria mapping system and scoring algorithm for the Frieght Agent application, enabling intelligent load matching and ranking based on weighted business value factors.

## Search Filters JSON Schema

### LoadSearchRequest Schema

```kotlin
@Serializable
data class LoadSearchRequest(
    // Geographic criteria
    val lanes: List<Lane>? = null,
    val originRadius: RadiusSearch? = null,
    val destinationRadius: RadiusSearch? = null,
    
    // Equipment criteria
    val equipmentTypes: List<String> = emptyList(),
    val equipmentLengthMin: Double? = null,
    val equipmentLengthMax: Double? = null,
    
    // Date criteria
    val pickupDateStart: Instant? = null,
    val pickupDateEnd: Instant? = null,
    val deliveryDateStart: Instant? = null,
    val deliveryDateEnd: Instant? = null,
    
    // Rate criteria
    val rpmMin: Double? = null,
    val rpmMax: Double? = null,
    val totalRateMin: Double? = null,
    val totalRateMax: Double? = null,
    
    // Distance criteria
    val maxDeadheadMiles: Double? = null,
    val minTotalMiles: Double? = null,
    val maxTotalMiles: Double? = null,
    
    // Load characteristics
    val weightMin: Double? = null,
    val weightMax: Double? = null,
    val hazmatAllowed: Boolean? = null,
    
    // Broker criteria
    val approvedBrokers: List<String> = emptyList(),
    val blockedBrokers: List<String> = emptyList(),
    val minBrokerRating: Double? = null,
    
    // Service criteria
    val instantAcceptOnly: Boolean = false,
    val rateIntelligenceRequired: Boolean = false,
    
    // Pagination
    val limit: Int = 50,
    val offset: Int = 0
)

@Serializable
data class Lane(
    val origin: LocationCriteria,
    val destination: LocationCriteria
)

@Serializable
data class LocationCriteria(
    val city: String? = null,
    val state: String? = null,
    val zipCode: String? = null,
    val lat: Double? = null,
    val lon: Double? = null,
    val radiusMiles: Double = 0.0
)

@Serializable
data class RadiusSearch(
    val centerLat: Double,
    val centerLon: Double,
    val radiusMiles: Double,
    val address: String? = null
)
```

### Example Search Filter JSON

```json
{
  "lanes": [
    {
      "origin": {
        "city": "Dallas",
        "state": "TX",
        "radiusMiles": 25
      },
      "destination": {
        "city": "Chicago", 
        "state": "IL",
        "radiusMiles": 50
      }
    }
  ],
  "equipmentTypes": ["Reefer", "Refrigerated"],
  "pickupDateStart": "2024-01-15T00:00:00Z",
  "pickupDateEnd": "2024-01-22T23:59:59Z",
  "rpmMin": 2.5,
  "maxDeadheadMiles": 20,
  "instantAcceptOnly": false,
  "approvedBrokers": ["BROKER123", "BROKER456"],
  "minBrokerRating": 4.0,
  "limit": 25
}
```

## Scoring Formula (Total = 100 points)

### Component Weights

1. **RPM (40 points)**: Rate per mile - primary value indicator
2. **Deadhead Distance (20 points)**: Miles to pickup location
3. **Broker Rating (15 points)**: Broker reliability and payment history
4. **Days to Pay (10 points)**: Payment terms and history
5. **Equipment Fit (10 points)**: Equipment type match quality
6. **Instant Accept (5 points)**: Booking convenience bonus

### Scoring Algorithm Implementation

```kotlin
@Singleton
class LoadScoringEngine @Inject constructor(
    private val brokerRepository: BrokerRepository,
    private val userPreferencesRepository: UserPreferencesRepository
) {
    
    companion object {
        // Scoring weights (total = 100)
        private const val RPM_WEIGHT = 40.0
        private const val DEADHEAD_WEIGHT = 20.0
        private const val BROKER_RATING_WEIGHT = 15.0
        private const val DAYS_TO_PAY_WEIGHT = 10.0
        private const val EQUIPMENT_FIT_WEIGHT = 10.0
        private const val INSTANT_ACCEPT_WEIGHT = 5.0
        
        // Default thresholds
        private const val RPM_MIN_DEFAULT = 1.5
        private const val RPM_IDEAL_DEFAULT = 2.5
        private const val MAX_DEADHEAD_DEFAULT = 50.0
        
        // Maximum values for normalization
        private const val MAX_BROKER_RATING = 5.0
        private const val MAX_DAYS_TO_PAY = 90.0
        private const val MAX_REASONABLE_DEADHEAD = 500.0
    }
    
    suspend fun scoreLoad(
        load: NormalizedLoad,
        searchCriteria: LoadSearchRequest,
        userId: String,
        userLocation: Location? = null
    ): LoadScore {
        
        val userPrefs = userPreferencesRepository.getUserPreferences(userId)
        val rpmMin = searchCriteria.rpmMin ?: userPrefs.rpmMin ?: RPM_MIN_DEFAULT
        val rpmIdeal = userPrefs.rpmIdeal ?: RPM_IDEAL_DEFAULT
        val maxDeadhead = searchCriteria.maxDeadheadMiles ?: MAX_DEADHEAD_DEFAULT
        
        // Calculate individual component scores
        val rpmScore = calculateRpmScore(load.rateInfo.rpm, rpmMin, rpmIdeal)
        val deadheadScore = calculateDeadheadScore(
            load.deadheadMiles, 
            maxDeadhead, 
            userLocation, 
            load.origin
        )
        val brokerScore = calculateBrokerScore(load.broker.id)
        val daysToPayScore = calculateDaysToPayScore(load.broker.id)
        val equipmentScore = calculateEquipmentScore(
            load.equipmentType, 
            searchCriteria.equipmentTypes
        )
        val instantAcceptScore = calculateInstantAcceptScore(load.instantAccept)
        
        // Calculate weighted total score
        val totalScore = (rpmScore * RPM_WEIGHT / 100) +
                        (deadheadScore * DEADHEAD_WEIGHT / 100) +
                        (brokerScore * BROKER_RATING_WEIGHT / 100) +
                        (daysToPayScore * DAYS_TO_PAY_WEIGHT / 100) +
                        (equipmentScore * EQUIPMENT_FIT_WEIGHT / 100) +
                        (instantAcceptScore * INSTANT_ACCEPT_WEIGHT / 100)
        
        return LoadScore(
            loadId = load.id,
            totalScore = totalScore,
            rpmScore = rpmScore,
            deadheadScore = deadheadScore,
            brokerScore = brokerScore,
            daysToPayScore = daysToPayScore,
            equipmentScore = equipmentScore,
            instantAcceptScore = instantAcceptScore,
            breakdown = ScoreBreakdown(
                rpmPoints = rpmScore * RPM_WEIGHT / 100,
                deadheadPoints = deadheadScore * DEADHEAD_WEIGHT / 100,
                brokerPoints = brokerScore * BROKER_RATING_WEIGHT / 100,
                daysToPayPoints = daysToPayScore * DAYS_TO_PAY_WEIGHT / 100,
                equipmentPoints = equipmentScore * EQUIPMENT_FIT_WEIGHT / 100,
                instantAcceptPoints = instantAcceptScore * INSTANT_ACCEPT_WEIGHT / 100
            )
        )
    }
    
    private fun calculateRpmScore(actualRpm: Double, minRpm: Double, idealRpm: Double): Double {
        return when {
            actualRpm < minRpm -> 0.0 // Below minimum threshold
            actualRpm >= idealRpm -> 100.0 // At or above ideal
            else -> {
                // Linear scaling between min and ideal
                ((actualRpm - minRpm) / (idealRpm - minRpm)) * 100.0
            }
        }.coerceIn(0.0, 100.0)
    }
    
    private suspend fun calculateDeadheadScore(
        deadheadMiles: Double,
        maxDeadhead: Double,
        userLocation: Location?,
        loadOrigin: Location
    ): Double {
        // Use actual deadhead if provided, otherwise calculate from user location
        val effectiveDeadhead = if (userLocation != null) {
            calculateDistance(userLocation, loadOrigin)
        } else {
            deadheadMiles
        }
        
        return when {
            effectiveDeadhead <= 0 -> 100.0 // Perfect - no deadhead
            effectiveDeadhead > maxDeadhead -> 0.0 // Exceeds maximum
            else -> {
                // Inverse scoring - less deadhead = higher score
                100.0 - ((effectiveDeadhead / maxDeadhead) * 100.0)
            }
        }.coerceIn(0.0, 100.0)
    }
    
    private suspend fun calculateBrokerScore(brokerId: String): Double {
        val broker = brokerRepository.getBrokerById(brokerId)
        
        return if (broker?.rating != null) {
            // Convert 5-star rating to percentage
            (broker.rating / MAX_BROKER_RATING) * 100.0
        } else {
            50.0 // Default score for unknown brokers
        }.coerceIn(0.0, 100.0)
    }
    
    private suspend fun calculateDaysToPayScore(brokerId: String): Double {
        val broker = brokerRepository.getBrokerById(brokerId)
        val averageDaysToPay = broker?.averageDaysToPay ?: 30.0
        
        return when {
            averageDaysToPay <= 7 -> 100.0 // Weekly pay - excellent
            averageDaysToPay <= 14 -> 85.0 // Bi-weekly - very good
            averageDaysToPay <= 30 -> 70.0 // Monthly - good
            averageDaysToPay <= 45 -> 40.0 // 1.5 months - poor
            averageDaysToPay <= 60 -> 20.0 // 2 months - very poor
            else -> 0.0 // Over 60 days - unacceptable
        }.coerceIn(0.0, 100.0)
    }
    
    private fun calculateEquipmentScore(
        loadEquipmentType: String,
        preferredEquipmentTypes: List<String>
    ): Double {
        return if (preferredEquipmentTypes.isEmpty()) {
            100.0 // No preference specified
        } else {
            val normalizedLoadType = normalizeEquipmentType(loadEquipmentType)
            val normalizedPreferred = preferredEquipmentTypes.map { normalizeEquipmentType(it) }
            
            when {
                normalizedPreferred.contains(normalizedLoadType) -> 100.0 // Exact match
                isCompatibleEquipmentType(normalizedLoadType, normalizedPreferred) -> 75.0 // Compatible
                else -> 25.0 // Different but possible
            }
        }
    }
    
    private fun calculateInstantAcceptScore(hasInstantAccept: Boolean): Double {
        return if (hasInstantAccept) 100.0 else 0.0
    }
    
    private fun normalizeEquipmentType(equipmentType: String): String {
        return when (equipmentType.uppercase().trim()) {
            "DRY_VAN", "DRY VAN", "VAN", "DRYVAN" -> "DRY_VAN"
            "REEFER", "REFRIGERATED", "TEMP_CONTROLLED" -> "REEFER"
            "FLATBED", "FLAT", "FLAT_BED" -> "FLATBED"
            "STEP_DECK", "STEPDECK", "STEP DECK" -> "STEP_DECK"
            "LOWBOY", "LOW_BOY", "LOW BOY" -> "LOWBOY"
            "CONESTOGA", "CURTAIN_SIDE" -> "CONESTOGA"
            "TANKER", "TANK" -> "TANKER"
            else -> equipmentType.uppercase()
        }
    }
    
    private fun isCompatibleEquipmentType(
        loadType: String,
        preferredTypes: List<String>
    ): Boolean {
        // Define equipment compatibility matrix
        val compatibilityMap = mapOf(
            "DRY_VAN" to listOf("FLATBED", "STEP_DECK"), // Can sometimes use flatbed for dry goods
            "FLATBED" to listOf("DRY_VAN", "STEP_DECK"), // Flexible equipment
            "STEP_DECK" to listOf("FLATBED", "DRY_VAN"), // Can handle various loads
            "REEFER" to listOf("DRY_VAN") // Reefer can carry dry goods (less efficient)
        )
        
        val compatibleTypes = compatibilityMap[loadType] ?: emptyList()
        return compatibleTypes.any { preferredTypes.contains(it) }
    }
}

@Serializable
data class LoadScore(
    val loadId: String,
    val totalScore: Double,
    val rpmScore: Double,
    val deadheadScore: Double,
    val brokerScore: Double,
    val daysToPayScore: Double,
    val equipmentScore: Double,
    val instantAcceptScore: Double,
    val breakdown: ScoreBreakdown
)

@Serializable
data class ScoreBreakdown(
    val rpmPoints: Double,
    val deadheadPoints: Double,
    val brokerPoints: Double,
    val daysToPayPoints: Double,
    val equipmentPoints: Double,
    val instantAcceptPoints: Double
) {
    val totalPoints: Double get() = rpmPoints + deadheadPoints + brokerPoints + 
                                   daysToPayPoints + equipmentPoints + instantAcceptPoints
}
```

## Tie-Breaker Rules

When multiple loads have identical scores, apply the following tie-breakers in order:

1. **Higher RPM** - Better rate per mile
2. **Lower Deadhead Distance** - Less empty miles
3. **Earlier Pickup Date** - More urgent loads prioritized
4. **Higher Broker Rating** - More reliable brokers
5. **Instant Accept Available** - Faster booking capability
6. **Load Posting Time** - More recently posted loads
7. **Load ID (Lexicographic)** - Consistent deterministic ordering

```kotlin
class LoadScoreComparator : Comparator<ScoredLoad> {
    override fun compare(load1: ScoredLoad, load2: ScoredLoad): Int {
        // Primary: Total score (descending)
        val scoreComparison = load2.score.totalScore.compareTo(load1.score.totalScore)
        if (scoreComparison != 0) return scoreComparison
        
        // Tie-breaker 1: Higher RPM
        val rpmComparison = load2.load.rateInfo.rpm.compareTo(load1.load.rateInfo.rpm)
        if (rpmComparison != 0) return rpmComparison
        
        // Tie-breaker 2: Lower deadhead
        val deadheadComparison = load1.load.deadheadMiles.compareTo(load2.load.deadheadMiles)
        if (deadheadComparison != 0) return deadheadComparison
        
        // Tie-breaker 3: Earlier pickup date
        val pickupComparison = load1.load.pickupDate.compareTo(load2.load.pickupDate)
        if (pickupComparison != 0) return pickupComparison
        
        // Tie-breaker 4: Higher broker rating
        val brokerComparison = load2.score.brokerScore.compareTo(load1.score.brokerScore)
        if (brokerComparison != 0) return brokerComparison
        
        // Tie-breaker 5: Instant accept available
        val instantAcceptComparison = load2.load.instantAccept.compareTo(load1.load.instantAccept)
        if (instantAcceptComparison != 0) return instantAcceptComparison
        
        // Tie-breaker 6: More recent posting time
        val postingTimeComparison = load2.load.postingTime.compareTo(load1.load.postingTime)
        if (postingTimeComparison != 0) return postingTimeComparison
        
        // Tie-breaker 7: Lexicographic load ID for deterministic ordering
        return load1.load.id.compareTo(load2.load.id)
    }
}
```

## Natural Language to Filter Mapping

### Example 1: "Reefer loads Dallas→Chicago paying ≥2.5"

**Natural Language Parse**:
- Equipment: "Reefer" → `equipmentTypes: ["Reefer", "Refrigerated"]`
- Origin: "Dallas" → `origin: {city: "Dallas", state: "TX", radiusMiles: 25}`
- Destination: "Chicago" → `destination: {city: "Chicago", state: "IL", radiusMiles: 50}`
- Rate: "paying ≥2.5" → `rpmMin: 2.5`

**Generated JSON**:
```json
{
  "lanes": [
    {
      "origin": {
        "city": "Dallas",
        "state": "TX", 
        "radiusMiles": 25
      },
      "destination": {
        "city": "Chicago",
        "state": "IL",
        "radiusMiles": 50
      }
    }
  ],
  "equipmentTypes": ["Reefer", "Refrigerated"],
  "rpmMin": 2.5,
  "limit": 50
}
```

### Example 2: "Flatbed within 100mi Atlanta→Florida next week"

**Natural Language Parse**:
- Equipment: "Flatbed" → `equipmentTypes: ["Flatbed"]`
- Deadhead: "within 100mi" → `maxDeadheadMiles: 100`
- Origin: "Atlanta" → `origin: {city: "Atlanta", state: "GA", radiusMiles: 25}`
- Destination: "Florida" → `destination: {state: "FL", radiusMiles: 0}`
- Timing: "next week" → Calculate date range

**Generated JSON**:
```json
{
  "lanes": [
    {
      "origin": {
        "city": "Atlanta",
        "state": "GA",
        "radiusMiles": 25
      },
      "destination": {
        "state": "FL",
        "radiusMiles": 0
      }
    }
  ],
  "equipmentTypes": ["Flatbed"],
  "maxDeadheadMiles": 100,
  "pickupDateStart": "2024-01-22T00:00:00Z",
  "pickupDateEnd": "2024-01-28T23:59:59Z",
  "limit": 50
}
```

### Example 3: "Dry van ≤20 deadhead miles ≥$2/mile"

**Natural Language Parse**:
- Equipment: "Dry van" → `equipmentTypes: ["Dry_Van", "Van"]`
- Deadhead: "≤20 deadhead miles" → `maxDeadheadMiles: 20`
- Rate: "≥$2/mile" → `rpmMin: 2.0`

**Generated JSON**:
```json
{
  "equipmentTypes": ["Dry_Van", "Van"],
  "maxDeadheadMiles": 20,
  "rpmMin": 2.0,
  "limit": 50
}
```

## Natural Language Parser Implementation

```kotlin
@Singleton
class NaturalLanguageSearchParser @Inject constructor() {
    
    private val equipmentPatterns = mapOf(
        Regex("(?i)\\b(dry\\s*van|van)\\b") to listOf("Dry_Van", "Van"),
        Regex("(?i)\\b(reefer|refrigerated|temp\\s*controlled)\\b") to listOf("Reefer", "Refrigerated"),
        Regex("(?i)\\b(flatbed|flat\\s*bed|flat)\\b") to listOf("Flatbed"),
        Regex("(?i)\\b(step\\s*deck|stepdeck)\\b") to listOf("Step_Deck"),
        Regex("(?i)\\b(lowboy|low\\s*boy)\\b") to listOf("Lowboy"),
        Regex("(?i)\\b(tanker|tank)\\b") to listOf("Tanker")
    )
    
    private val ratePatterns = mapOf(
        Regex("(?i)paying\\s*≥\\s*\\$?([0-9.]+)") to "rpmMin",
        Regex("(?i)≥\\s*\\$?([0-9.]+)\\s*/\\s*mi") to "rpmMin",
        Regex("(?i)≥\\s*\\$?([0-9.]+)\\s*per\\s*mile") to "rpmMin",
        Regex("(?i)paying\\s*≤\\s*\\$?([0-9.]+)") to "rpmMax",
        Regex("(?i)≤\\s*\\$?([0-9.]+)\\s*/\\s*mi") to "rpmMax"
    )
    
    private val deadheadPatterns = mapOf(
        Regex("(?i)≤\\s*([0-9.]+)\\s*deadhead\\s*mi") to "maxDeadheadMiles",
        Regex("(?i)within\\s*([0-9.]+)\\s*mi") to "maxDeadheadMiles",
        Regex("(?i)deadhead\\s*≤\\s*([0-9.]+)") to "maxDeadheadMiles"
    )
    
    private val locationPatterns = mapOf(
        Regex("(?i)([A-Za-z\\s]+)→([A-Za-z\\s]+)") to "lane",
        Regex("(?i)from\\s+([A-Za-z\\s]+)\\s+to\\s+([A-Za-z\\s]+)") to "lane"
    )
    
    private val timePatterns = mapOf(
        Regex("(?i)next\\s*week") to "nextWeek",
        Regex("(?i)this\\s*week") to "thisWeek",
        Regex("(?i)tomorrow") to "tomorrow",
        Regex("(?i)today") to "today"
    )
    
    fun parseSearchQuery(query: String): LoadSearchRequest {
        val builder = LoadSearchRequestBuilder()
        
        // Parse equipment types
        equipmentPatterns.forEach { (pattern, equipment) ->
            if (pattern.containsMatchIn(query)) {
                builder.addEquipmentTypes(equipment)
            }
        }
        
        // Parse rate criteria
        ratePatterns.forEach { (pattern, field) ->
            pattern.find(query)?.let { match ->
                val value = match.groupValues[1].toDoubleOrNull()
                if (value != null) {
                    when (field) {
                        "rpmMin" -> builder.setRpmMin(value)
                        "rpmMax" -> builder.setRpmMax(value)
                    }
                }
            }
        }
        
        // Parse deadhead criteria
        deadheadPatterns.forEach { (pattern, field) ->
            pattern.find(query)?.let { match ->
                val value = match.groupValues[1].toDoubleOrNull()
                if (value != null && field == "maxDeadheadMiles") {
                    builder.setMaxDeadheadMiles(value)
                }
            }
        }
        
        // Parse locations and lanes
        locationPatterns.forEach { (pattern, _) ->
            pattern.find(query)?.let { match ->
                val origin = match.groupValues[1].trim()
                val destination = match.groupValues[2].trim()
                
                val lane = Lane(
                    origin = parseLocationCriteria(origin),
                    destination = parseLocationCriteria(destination)
                )
                builder.addLane(lane)
            }
        }
        
        // Parse time criteria
        timePatterns.forEach { (pattern, timeType) ->
            if (pattern.containsMatchIn(query)) {
                val dateRange = calculateDateRange(timeType)
                builder.setPickupDateRange(dateRange.first, dateRange.second)
            }
        }
        
        // Parse special requirements
        if (Regex("(?i)instant\\s*accept").containsMatchIn(query)) {
            builder.setInstantAcceptOnly(true)
        }
        
        return builder.build()
    }
    
    private fun parseLocationCriteria(location: String): LocationCriteria {
        // Simple parsing - in production would use geocoding service
        val parts = location.split(",").map { it.trim() }
        
        return when {
            parts.size >= 2 -> LocationCriteria(
                city = parts[0],
                state = parts[1],
                radiusMiles = 25.0
            )
            location.length == 2 -> LocationCriteria(
                state = location.uppercase(),
                radiusMiles = 0.0
            )
            else -> LocationCriteria(
                city = location,
                radiusMiles = 25.0
            )
        }
    }
    
    private fun calculateDateRange(timeType: String): Pair<Instant, Instant> {
        val now = Clock.System.now()
        val today = now.toLocalDateTime(TimeZone.currentSystemDefault()).date
        
        return when (timeType) {
            "today" -> {
                val start = today.atStartOfDayIn(TimeZone.currentSystemDefault())
                val end = today.plus(1, DateTimeUnit.DAY).atStartOfDayIn(TimeZone.currentSystemDefault())
                start to end
            }
            "tomorrow" -> {
                val tomorrowDate = today.plus(1, DateTimeUnit.DAY)
                val start = tomorrowDate.atStartOfDayIn(TimeZone.currentSystemDefault())
                val end = tomorrowDate.plus(1, DateTimeUnit.DAY).atStartOfDayIn(TimeZone.currentSystemDefault())
                start to end
            }
            "thisWeek" -> {
                val weekStart = today
                val weekEnd = today.plus(7, DateTimeUnit.DAY)
                val start = weekStart.atStartOfDayIn(TimeZone.currentSystemDefault())
                val end = weekEnd.atStartOfDayIn(TimeZone.currentSystemDefault())
                start to end
            }
            "nextWeek" -> {
                val nextWeekStart = today.plus(7, DateTimeUnit.DAY)
                val nextWeekEnd = today.plus(14, DateTimeUnit.DAY)
                val start = nextWeekStart.atStartOfDayIn(TimeZone.currentSystemDefault())
                val end = nextWeekEnd.atStartOfDayIn(TimeZone.currentSystemDefault())
                start to end
            }
            else -> {
                // Default to next 7 days
                val start = now
                val end = now.plus(7, DateTimeUnit.DAY)
                start to end
            }
        }
    }
}
```

## Example Scoring Calculations

### Sample Load Data

**Load A**: NYC → LA Dry Van
- RPM: $3.2
- Deadhead: 8 miles
- Broker: 4.5/5 rating, 14 days to pay
- Equipment: Exact match (Dry Van requested)
- Instant Accept: Yes

**Load B**: Dallas → Houston Flatbed  
- RPM: $2.1
- Deadhead: 35 miles
- Broker: 3.8/5 rating, 45 days to pay
- Equipment: Compatible match (Flatbed can carry dry goods)
- Instant Accept: No

**Load C**: Miami → Orlando Reefer
- RPM: $2.7
- Deadhead: 15 miles
- Broker: 4.8/5 rating, 7 days to pay
- Equipment: Different type (Reefer vs Dry Van requested)
- Instant Accept: Yes

### Detailed Scoring Calculation

**Thresholds Used**:
- RPM Min: 1.5, RPM Ideal: 2.5
- Max Deadhead: 50 miles
- Equipment Requested: Dry Van

#### Load A Scoring:
```
RPM Score: (3.2 >= 2.5) = 100% → 100 points
  Points: 100 × 40% = 40.0

Deadhead Score: (8 miles) = 100 - (8/50 × 100) = 84% → 84 points
  Points: 84 × 20% = 16.8

Broker Score: (4.5/5.0) × 100 = 90% → 90 points
  Points: 90 × 15% = 13.5

Days to Pay Score: (14 days) = 85% → 85 points
  Points: 85 × 10% = 8.5

Equipment Score: Exact match = 100% → 100 points
  Points: 100 × 10% = 10.0

Instant Accept Score: Yes = 100% → 100 points
  Points: 100 × 5% = 5.0

TOTAL SCORE: 40.0 + 16.8 + 13.5 + 8.5 + 10.0 + 5.0 = 93.8
```

#### Load B Scoring:
```
RPM Score: (2.1 - 1.5)/(2.5 - 1.5) × 100 = 60% → 60 points
  Points: 60 × 40% = 24.0

Deadhead Score: 100 - (35/50 × 100) = 30% → 30 points
  Points: 30 × 20% = 6.0

Broker Score: (3.8/5.0) × 100 = 76% → 76 points
  Points: 76 × 15% = 11.4

Days to Pay Score: (45 days) = 40% → 40 points
  Points: 40 × 10% = 4.0

Equipment Score: Compatible match = 75% → 75 points
  Points: 75 × 10% = 7.5

Instant Accept Score: No = 0% → 0 points
  Points: 0 × 5% = 0.0

TOTAL SCORE: 24.0 + 6.0 + 11.4 + 4.0 + 7.5 + 0.0 = 52.9
```

#### Load C Scoring:
```
RPM Score: (2.7 >= 2.5) = 100% → 100 points
  Points: 100 × 40% = 40.0

Deadhead Score: 100 - (15/50 × 100) = 70% → 70 points
  Points: 70 × 20% = 14.0

Broker Score: (4.8/5.0) × 100 = 96% → 96 points
  Points: 96 × 15% = 14.4

Days to Pay Score: (7 days) = 100% → 100 points
  Points: 100 × 10% = 10.0

Equipment Score: Different type = 25% → 25 points
  Points: 25 × 10% = 2.5

Instant Accept Score: Yes = 100% → 100 points
  Points: 100 × 5% = 5.0

TOTAL SCORE: 40.0 + 14.0 + 14.4 + 10.0 + 2.5 + 5.0 = 85.9
```

### Final Ranking:
1. **Load A**: 93.8 points (Best overall - excellent RPM, low deadhead, exact equipment match)
2. **Load C**: 85.9 points (Good RPM and broker, but wrong equipment type)  
3. **Load B**: 52.9 points (Lower RPM, high deadhead, slow pay, no instant accept)

## Configuration Management

### Scoring Configuration

```kotlin
@Serializable
data class ScoringConfiguration(
    val weights: ScoringWeights = ScoringWeights(),
    val thresholds: ScoringThresholds = ScoringThresholds(),
    val equipmentCompatibility: Map<String, List<String>> = defaultEquipmentCompatibility()
)

@Serializable
data class ScoringWeights(
    val rpmWeight: Double = 40.0,
    val deadheadWeight: Double = 20.0,
    val brokerRatingWeight: Double = 15.0,
    val daysToPayWeight: Double = 10.0,
    val equipmentFitWeight: Double = 10.0,
    val instantAcceptWeight: Double = 5.0
) {
    val totalWeight: Double get() = rpmWeight + deadheadWeight + brokerRatingWeight + 
                                   daysToPayWeight + equipmentFitWeight + instantAcceptWeight
    
    init {
        require(abs(totalWeight - 100.0) < 0.01) { 
            "Scoring weights must sum to 100, got $totalWeight" 
        }
    }
}

@Serializable
data class ScoringThresholds(
    val rpmMin: Double = 1.5,
    val rpmIdeal: Double = 2.5,
    val maxDeadhead: Double = 50.0,
    val maxBrokerRating: Double = 5.0,
    val maxDaysToPay: Double = 90.0
)

fun defaultEquipmentCompatibility(): Map<String, List<String>> = mapOf(
    "DRY_VAN" to listOf("FLATBED", "STEP_DECK"),
    "FLATBED" to listOf("DRY_VAN", "STEP_DECK"),
    "STEP_DECK" to listOf("FLATBED", "DRY_VAN"),
    "REEFER" to listOf("DRY_VAN"),
    "CONESTOGA" to listOf("FLATBED", "DRY_VAN")
)
```

## Testing Framework

### Scoring Algorithm Tests

```kotlin
@RunWith(JUnit4::class)
class LoadScoringEngineTest {
    
    @Mock
    private lateinit var brokerRepository: BrokerRepository
    
    @Mock
    private lateinit var userPreferencesRepository: UserPreferencesRepository
    
    private lateinit var scoringEngine: LoadScoringEngine
    
    @Before
    fun setup() {
        MockitoAnnotations.openMocks(this)
        scoringEngine = LoadScoringEngine(brokerRepository, userPreferencesRepository)
    }
    
    @Test
    fun `perfect load scores 100 points`() = runTest {
        // Arrange
        val perfectLoad = createTestLoad(
            rpm = 3.0,
            deadheadMiles = 0.0,
            equipmentType = "Dry_Van",
            instantAccept = true
        )
        
        val mockBroker = createMockBroker(rating = 5.0, averageDaysToPay = 7.0)
        whenever(brokerRepository.getBrokerById(any())).thenReturn(mockBroker)
        whenever(userPreferencesRepository.getUserPreferences(any()))
            .thenReturn(createDefaultUserPrefs())
        
        val searchCriteria = LoadSearchRequest(equipmentTypes = listOf("Dry_Van"))
        
        // Act
        val score = scoringEngine.scoreLoad(perfectLoad, searchCriteria, "test-user")
        
        // Assert
        assertEquals(100.0, score.totalScore, 0.01)
        assertEquals(100.0, score.rpmScore, 0.01)
        assertEquals(100.0, score.deadheadScore, 0.01)
        assertEquals(100.0, score.brokerScore, 0.01)
        assertEquals(100.0, score.daysToPayScore, 0.01)
        assertEquals(100.0, score.equipmentScore, 0.01)
        assertEquals(100.0, score.instantAcceptScore, 0.01)
    }
    
    @Test
    fun `load below RPM minimum scores zero for RPM`() = runTest {
        // Arrange
        val lowRpmLoad = createTestLoad(rpm = 1.0) // Below 1.5 minimum
        val searchCriteria = LoadSearchRequest(rpmMin = 1.5)
        
        whenever(userPreferencesRepository.getUserPreferences(any()))
            .thenReturn(createDefaultUserPrefs())
        
        // Act
        val score = scoringEngine.scoreLoad(lowRpmLoad, searchCriteria, "test-user")
        
        // Assert
        assertEquals(0.0, score.rpmScore, 0.01)
        assertTrue(score.totalScore < 60.0) // Should be significantly lower
    }
    
    @Test
    fun `tie-breaker rules work correctly`() {
        // Arrange
        val load1 = ScoredLoad(createTestLoad(id = "LOAD_1", rpm = 2.5), createTestScore(85.0))
        val load2 = ScoredLoad(createTestLoad(id = "LOAD_2", rpm = 2.7), createTestScore(85.0))
        val load3 = ScoredLoad(createTestLoad(id = "LOAD_3", rpm = 2.5), createTestScore(85.0))
        
        val comparator = LoadScoreComparator()
        val loads = listOf(load1, load2, load3)
        
        // Act
        val sortedLoads = loads.sortedWith(comparator)
        
        // Assert
        assertEquals("LOAD_2", sortedLoads[0].load.id) // Higher RPM wins tie-breaker
        assertEquals("LOAD_1", sortedLoads[1].load.id) // Lexicographic tie-breaker
        assertEquals("LOAD_3", sortedLoads[2].load.id)
    }
}
```

---

*Search Criteria and Scoring Specification v1.0 - Created 2025-09-14*
*Classification: Internal Use - System Architecture*