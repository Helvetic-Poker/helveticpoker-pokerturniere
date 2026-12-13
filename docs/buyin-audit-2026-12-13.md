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

## Deployment and artifact verification (completed 2026-12-13)
- Data commit: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/4c84de7ad913920c6b75331d12ddce4e0b3799f5
- Tournament data quality workflow: SUCCESS, run 49079608630.
- Pages generation/deployment workflow: SUCCESS, run 49079608619.
- Pages artifact: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/49079608619/artifacts/16661871814
- Artifact SHA-256: b0d253289a2d56de212cda9757c754854087a48b724082afec7d36a5cdf18ddb.
- Downloaded ZIP and inspected embedded TAR: nine tournament JSON files (1,067 records total), two cash-game JSON files, 1,067 tournament detail pages, 18 organizer pages, 1,138 HTML files overall.
- The three new detail pages for 17.12 and 19.12 were present. Their generated Event JSON-LD contained the correct dates, times and buy-in descriptions.
- Live homepage fetch still showed 12.12.2026 and 0 tournaments for “Heute”; direct crawler fetches of the three new detail pages failed. Treat this as a stale/incomplete public crawler view, not as evidence that the Pages deployment failed.
- Pagination blocker: the visible main calendar contained 100 rows and ended at 18.12.2026; page=2 and direct date filters for 19.12.2026 were inaccessible. Organizer filters gave partial later-December coverage, not an exhaustive national export.
