# Buy-in.info reconciliation – 2026-12-13

## Scope and limitations
The current Buy-in.info main calendar and current organizer-filter/search-index views were checked. The accessible main-calendar/search snapshot shows the upcoming range beginning 13 December; organizer views were separately checked for Another Poker Basel, Prestige Poker Dietlikon, Capital Poker Club Bern, Grand Casino Luzern, and other visible providers. Cash Games and explicit closure placeholders were excluded.

The main calendar remains a bounded/paginated view. Its later pages could not be exhaustively extracted, so coverage for all Swiss providers through 31 December 2026 is not certified. No recurring schedule was extrapolated.

## Changes committed
Three explicitly listed tournaments were missing and added:
- 17.12.2026 19:00 – AZ Poker Club Bern, “AZ Win The Button!! Monster Stack”, CHF 70+20.
- 19.12.2026 17:00 – STATION Poker Club, “Master Ring 2026”, CHF 200+40.
- 19.12.2026 19:00 – AZ Poker Club Bern, “AZ Champioship Serie 4”, CHF 100+40.

Eleven existing start times were changed from TBA only where the current dated Buy-in.info calendar row supplied a time:
- 16.12: AZ Poker Club Bern / Monster Stack 100K, 20 min Level → 19:00.
- 16.12: Munot Poker / NEW COOL WEDNESDAY → 19:00.
- 17.12: FOIF DRÜ / Freeroll → 18:00.
- 17.12: FOIF DRÜ / Happy Thursday → 19:30.
- 17.12: 24Poker / 24-Pre-X-Mas Special → 19:00.
- 19.12: FOIF DRÜ / Saturday Night 150k → 19:30.
- 19.12: FOIF DRÜ / Time Challenge → 22:30.
- 19.12: Pöstli Poker / Saturday Deep Century → 19:30.
- 19.12: Munot Poker / NEW DEEP STACK → 19:00.
- 19.12: 24Poker / Haidy's PLO Warm Up → 14:30.
- 19.12: 24Poker / 24-300er Kingpin Freezeout → 16:00.

A Munot NEW DEEP STACK event for 19.12 already existed under the correct date/title/buy-in; only its time was corrected, not duplicated. Variant/event type remain TBA for new events where the current calendar row did not specify them.

## Source priority
Current Buy-in.info main-calendar/organizer listings were preferred over older detail-page tables. Relevant current listings:
- https://buy-in.info/calendar
- https://buy-in.info/calendar?forganizer=226
- https://buy-in.info/calendar?forganizer=189
- https://buy-in.info/calendar?forganizer=493
- https://buy-in.info/calendar?forganizer=458
- https://buy-in.info/calendar?origin=searchch

## Validation
All nine data/*.json files were fetched from main and parsed. Event IDs and slugs were checked across all files. No duplicate IDs/slugs were found. Cash Games remain excluded from tournament data.

## Deployment verification
Deployment is triggered by the data commit. Workflow result, generated Pages artifact, and live-site verification are to be appended after those checks complete.
