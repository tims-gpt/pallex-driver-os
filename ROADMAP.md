# Pallex Driver OS Roadmap

## Phase 0 — Control Documents
Create the product bible, V1 scope, data model, acceptance tests, and build prompts.

## Phase 1 — Manual Load Decision Slice
Build the smallest complete useful loop:
- enter load
- calculate costs
- recommend bid/pass
- log decision
- log outcome

This proves the heart before touching API chaos.

## Phase 2 — Operation Mirror
Add:
- historical load storage
- dashboard
- revenue metrics
- true RPM
- all-in hourly
- lane summaries
- monthly debrief

## Phase 3 — BHX Data Import
Add:
- manual JSON import
- completed loads import
- earnings import
- raw payload storage
- normalized load records

## Phase 4 — BHX API Probe
Build a separate integration probe to confirm:
- login
- checkLogin
- token expiry
- earnings endpoint
- completed loads endpoint
- offer/load endpoints if available
- autoAccept endpoints if available
- bid endpoints if available

Do not let the app depend on unverified endpoints.

## Phase 5 — Bid Cockpit Upgrade
Add:
- cost floor
- smart target
- likely win band
- make-me-care price
- comfort cost
- reload/position estimate
- bid message generator
- decision/outcome tracking

## Phase 6 — Assistive Automation
Add:
- open BHX
- copy suggested bid
- copy bid note
- notification reminders
- Apple Shortcuts bridge

## Phase 7 — Guardrailed API Actions
Only after BHX endpoints are verified:
- confirmed API bid
- safe token handling
- audit log
- hard rule gates
- manual review fallback

## Phase 8 — Proof Packet
Add:
- BOL/POD photo
- signature
- seal photo
- dwell timer
- GPS timestamps later
- export packet

## Phase 9 — iPad Command Center
Add:
- split layout
- load list + bid cockpit + analytics
- map strategy later

## Future
- Mapbox positioning
- CarPlay
- Even G2 HUD
- multi-provider adapters
- driver network
- direct customer tools
