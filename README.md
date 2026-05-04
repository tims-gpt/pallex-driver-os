# Pallex Driver OS V1

Private single-user Expo app for an expedited cargo van owner-operator working through BHX.

This repo was created as owned code from the control pack. The starting workspace was empty, so the app has been scaffolded from scratch with the provided docs and sample BHX history copied into the project.

## Run

```bash
npm install
npm run start
```

Then open on iPhone/iPad with Expo Go, or run:

```bash
npm run ios
```

The dependency baseline targets Expo SDK 55, React Native 0.83, and React 19.2.

For the browser preview used during local development:

```bash
npm run web -- --port 4173 --host localhost
```

## Structure

- `src/domain/scoring` transparent bid/pass scoring rules
- `src/domain/normalizers` BHX completed-load JSON normalization
- `src/domain/laneIntelligence` lane keys, exact/regional/country matching, aggregates
- `src/domain/sampleLoads` five manual test loads
- `src/storage` local persistence and snapshot repository
- `src/screens` Home, Analyze Load, Bid Cockpit, Decision Log, Historical Data, Settings / Rules
- `docs` source-of-truth product docs
- `sample-data/2026-unit-615.json` imported BHX completed-load sample
- `tests/domainAcceptance.test.ts` lightweight acceptance tests

## What Works

- Manual BHX-style load entry.
- Five sample load buttons.
- Cross-border detection for US-only, Canada-only, US to Canada, Canada to US.
- Scoring for fuel, maintenance reserve, wait, border delay, estimated net, true RPM, all-in hourly, cost floor, smart target, suggested bid, make-me-care price.
- Recommendation output: `BID`, `BID_ONLY_IF`, `PASS`, `WATCH`, `MANUAL_REVIEW`.
- Top reasons use the V1 product voice, including unpaid pavement, weak position, border pricing, and thin hourly.
- Decision saving and outcome updates.
- Local persistence through AsyncStorage.
- BHX completed-load JSON import from pasted JSON or bundled Unit 615 sample.
- Raw payload archive plus normalized historical loads.
- Import summary with US/Canada/cross-border counts, averages, top regions, companies, and anonymized ID counts.
- Lane intelligence with exact, regional, country-pattern, and insufficient-history matching.
- Dark cockpit-style UI for iPhone and iPad.

## Stubbed For V1

- BHX API integration is intentionally not implemented.
- Destination strength is a placeholder until more lane/facility intelligence is available.
- Exchange-rate handling is a manual assumption, not live FX.
- PARS/PAPS and customs fields are placeholders for manual review.
- Proof packets, photos, CSV export, Apple Shortcuts, and API bidding belong after the core loop is stable.

## Tests

```bash
npm test
```

The acceptance tests cover high-deadhead recommendations, weak-position pricing, below-floor pass decisions, mode-sensitive scoring, cross-border manual review, BHX import normalization, cross-border summary counts, lane-intelligence fallback, low-sample bid restraint, decision logging, and no-history operation.
# pallex-driver-os
