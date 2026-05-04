# Acceptance Tests

These tests prevent AI slop. A feature is not accepted unless it passes clear tests.

## Manual Load Decision

### Test 1: Bad deadhead
Given:
- gross pay: 500
- loaded miles: 250
- deadhead: 180
- fuel MPG: 16
- fuel price: 3.50

Expected:
- app flags high unpaid pavement
- recommendation is PASS or BID ONLY IF
- explanation mentions deadhead

### Test 2: Good load, weak position
Given:
- gross pay clears target
- true RPM is acceptable
- destination has low reload score

Expected:
- recommendation does not simply say BID
- app says "Good load, weak position" or equivalent
- suggested bid includes positioning penalty

### Test 3: Below cost floor
Given:
- estimated net is below driver minimum

Expected:
- recommendation is PASS
- app shows cost floor
- app explains why

### Test 4: Override
Given:
- app recommends PASS
- driver selects Bid Custom

Expected:
- app requires/logs override reason
- decision history stores recommendation and actual driver action

### Test 5: Mode changes recommendation
Given the same load in:
- Cash Hunt
- Low Stress
- Homebound

Expected:
- scoring changes based on mode
- reasons explain the difference

## Bid Cockpit

### Test 6: Shows all required sections
Bid cockpit must show:
- The Pay
- The Pain
- The Position
- The Move

### Test 7: No black box
Every recommendation must show:
- confidence
- top reasons
- cost floor
- suggested bid

## Dashboard

### Test 8: No vanity-only metrics
Dashboard must show useful operating metrics:
- estimated net
- true RPM
- all-in hourly
- deadhead %
- loaded miles
- savings progress

## Data

### Test 9: Raw + normalized
Imported BHX data must store:
- raw payload
- normalized load/offer fields

## Product Scope

### Test 10: No V1 bloat
Reject generated work that adds:
- social network
- multi-driver fleet
- public marketplace
- CarPlay
- Even G2
unless specifically requested after V1 core works.
