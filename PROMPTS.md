# Build Prompts

## RORK / Prototype Prompt: Manual Load Decision Slice

Build only the Manual Load Decision vertical slice for Pallex Driver OS V1.

Do not add extra screens beyond:
- Home
- Manual Load Entry
- Bid Cockpit
- Decision Log
- Settings

The user must be able to:
1. Enter a BHX-style load manually.
2. Enter pickup, delivery, gross pay, loaded miles, deadhead, timing, weight, and notes.
3. Use saved vehicle/cost settings.
4. Calculate estimated fuel cost, maintenance reserve, estimated net, true RPM, all-in hourly, cost floor, smart target, and make-me-care price.
5. Receive BID / BID ONLY IF / PASS / WATCH / MANUAL REVIEW.
6. See reasons for the recommendation.
7. Save the decision.
8. Log outcome later.

Design:
Dark, premium, minimal, orange accent, strong typography. Not generic trucking SaaS.

Voice:
- Too much unpaid pavement.
- Good load, weak position.
- Price the exit.
- Pass unless they pay for the pain.

Important:
This is not a fleet app. This is a private single-driver BHX control tool.

## Cursor / Codex Prompt: Implement Scoring Engine

Implement a rules-based scoring engine for Pallex Driver OS.

Input:
- Offer
- VehicleProfile
- DriverProfile
- RuleSet
- Mode

Output:
- estimatedFuelCost
- maintenanceReserve
- estimatedNet
- trueRpm
- allInHourly
- costFloor
- smartTarget
- makeMeCarePrice
- recommendedAction
- confidence
- reasons[]

Rules:
- If estimated net is below minimum, recommend PASS.
- If deadhead exceeds max, recommend PASS or BID_ONLY_IF.
- If true RPM is below minimum, recommend BID_ONLY_IF or PASS.
- If destination position score is weak, add positioning penalty.
- If confidence is below threshold, recommend MANUAL_REVIEW.
- Always produce human-readable reasons.

Add tests for the acceptance scenarios in ACCEPTANCE_TESTS.md.
