# Data Model V1

## DriverProfile
- id
- name
- defaultMode
- savingsGoal
- monthlyRevenueTarget
- weeklyRevenueTarget

## VehicleProfile
- id
- name
- year
- make
- model
- mpgBaseline
- fuelPriceAssumption
- maintenanceReservePerMile
- insuranceMonthly
- overheadMonthly
- payloadComfortLimit
- rearLoadOnly
- notes

## Provider
- id
- name
- type
- status

## RawProviderPayload
- id
- providerId
- endpoint
- fetchedAt
- payloadJson
- notes

## Offer
- id
- providerId
- externalId
- pickupCity
- pickupState
- pickupTime
- deliveryCity
- deliveryState
- deliveryTime
- loadedMiles
- deadheadMiles
- grossPay
- weight
- pieces
- rawPayloadId
- status

## Load
- id
- offerId
- providerId
- status
- acceptedAt
- completedAt
- actualPay
- actualLoadedMiles
- actualDeadheadMiles
- notes

## BidDecision
- id
- offerId
- createdAt
- recommendedAction
- suggestedBid
- costFloor
- smartTarget
- makeMeCarePrice
- estimatedNet
- trueRpm
- allInHourly
- confidence
- reasons
- mode
- driverAction
- overrideReason

## BidOutcome
- id
- bidDecisionId
- outcome
- finalBid
- acceptedPay
- notes
- recordedAt

## RuleSet
- id
- name
- mode
- minGross
- minEstimatedNet
- minTrueRpm
- minAllInHourly
- maxDeadheadMiles
- maxDeadheadPercent
- requiredReloadScore
- comfortCostEnabled
- manualReviewBelowConfidence

## Facility
- id
- name
- city
- state
- averageDwellMinutes
- rearLoadFriendly
- parkingNotes
- checkInNotes
- driverNotes
- riskScore

## Lane
- id
- originRegion
- destinationRegion
- avgPay
- avgTrueRpm
- avgReloadWait
- notes

## TripEvent
- id
- loadId
- type
- timestamp
- location
- source
- notes

## Document
- id
- loadId
- type
- fileUri
- createdAt
- notes
