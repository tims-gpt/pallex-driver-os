# Pallex Driver OS V1 Scope

## V1 Definition

A private iOS/iPadOS app for one driver that helps make smarter BHX bidding and operations decisions.

## Primary Objective

Regain control of BHX bidding and operations by mirroring BHX data, applying driver-owned rules, producing bid/pass recommendations, and logging decisions/outcomes.

## Core Loop

1. Pull or manually enter BHX load/offer data.
2. Normalize it into Pallex internal schema.
3. Score it using driver rules, vehicle costs, deadhead, true RPM, estimated net, all-in hourly, position assumptions, and current mode.
4. Recommend BID / BID ONLY IF / PASS / WATCH / MANUAL REVIEW.
5. Generate suggested bid amount and reason.
6. Let driver submit manually, copy/open BHX, or later submit via API if supported.
7. Log decision and outcome.
8. Use history to improve future recommendations.

## V1 Must Include

### 1. Manual Load Decision Slice
The driver can manually enter a BHX load and receive:
- estimated fuel cost
- maintenance reserve
- estimated net
- true RPM
- all-in hourly
- cost floor
- suggested bid
- make-me-care price
- bid/pass recommendation
- reason bullets
- decision log

### 2. Driver / Vehicle Cost Profile
Fields:
- MPG baseline
- fuel price assumption
- maintenance reserve per mile
- insurance/overhead estimate
- minimum true RPM
- minimum net
- minimum all-in hourly
- max deadhead
- payload comfort threshold
- rear-load only warning

### 3. Rules Engine
Rules:
- minimum gross
- minimum estimated net
- minimum true RPM
- minimum all-in hourly
- max deadhead
- required reload score
- avoided regions
- preferred regions
- avoided facilities
- comfort cost toggle
- manual review thresholds

### 4. Bid Cockpit
Sections:
- The Pay
- The Pain
- The Position
- The Move

Actions:
- Bid Suggested
- Bid Custom
- Pass
- Watch
- Copy Bid Message
- Open BHX
- Log Outcome

### 5. My Operation Dashboard
Show:
- revenue
- estimated net
- loaded miles
- deadhead
- average true RPM
- average all-in hourly
- best/worst lanes
- savings-to-independence tracker
- weekly/monthly debrief

### 6. Data Storage
Store:
- raw payloads when available
- normalized loads
- decisions
- outcomes
- settings
- cost assumptions

## V1 Should Include

- iPad layout that uses space well
- JSON import for historical BHX data
- CSV export
- basic proof packet notes/photos
- bid message generator
- Apple Shortcuts ideas

## V1 Must Not Include Yet

- community/network
- multi-driver fleet
- public marketplace
- CarPlay
- Even G2 HUD
- full AI predictions
- ungated auto-bidding
- direct customer portal
- multiple provider integrations
- complex social features

## Automation Levels

### Level 1 — Assistive Bidding
App recommends. Driver submits manually.

### Level 2 — Confirmed Automation
App prepares action and asks for confirmation.

### Level 3 — Guardrailed Auto-Bid
App acts only when strict rules pass. This is not V1 unless API reliability is proven.

## V1 Success Criteria

V1 is successful when:

1. Driver can enter or import a BHX load.
2. App calculates true cost.
3. App recommends bid/pass with reasons.
4. Driver can override and log why.
5. App tracks outcome.
6. App improves visibility into operation.
7. Driver uses it before making real BHX decisions.
