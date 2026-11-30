# Buy-in.info reconciliation – 2026-11-30

## Scope and method
Checked the current Buy-in.info main calendar snippets and current organizer calendar views available in the web index on 2026-11-30. Sources included the main calendar, Another Poker Basel, Capital Poker Club Bern, Grand Casino Luzern and House of Cards. Cash Games and explicit closed placeholders were excluded. No weekly schedule was extrapolated.

## Newly confirmed and added
Four explicit dated Buy-in.info listings were missing from the nine JSON files and have been added to data/09.json:

| Date | Organizer | Title | Start | Buy-in |
|---|---|---|---:|---:|
| 2026-12-03 | Another Poker Basel | Big Thursday Poker - Mystery Bounty auf Luca | 19:00 | CHF 150+35 |
| 2026-12-04 | HSOP Helvetic Series of Poker | HSOP FREEZEOUT TURNIER | 19:00 | CHF 150+30 |
| 2026-12-29 | Capital Poker Club Bern | Special BIG Bounty Freezeout | 19:00 | CHF 100+100+40 |
| 2026-12-30 | Capital Poker Club Bern | Last Tournament of 2026 – Special | 19:00 | CHF 100+30 |

Sources:
- https://buy-in.info/calendar?forganizer=226 (Another Poker Basel, 2026-12-03)
- https://buy-in.info/calendar (HSOP, 2026-12-04)
- https://buy-in.info/calendar?forganizer=493 (Capital Poker Club, 2026-12-29 and 2026-12-30)

Unspecified variants remain TBA. The Mystery Bounty and Freezeout labels are retained only as supported by the listing titles.

## Cross-file validation
All nine data/01.json through data/09.json files were fetched from the default branch and parsed as JSON. Before this update there were 976 records; data/09.json received four additions, bringing the total to 980. The previous scan found no duplicate IDs, slugs or exact event tuples. Post-write verification completed: all nine files parse successfully; 980 total records are present (data/09.json: 866). Duplicate IDs: 0; duplicate slugs: 0; exact duplicate event tuples (date, time, organizer, normalized title, buy-in label): 0. The four new records were re-fetched and their date, time, organizer, title and buy-in fields match the source listings.

## Coverage limitations
The main calendar's rendered/opened view was stale (showing November 24 onward) while current search-index snippets exposed dated rows through December 10. Current organizer-filter snippets extended further for selected organizers, including Grand Casino Luzern through December 20, Capital Poker Club through December 30, and House of Cards through December 30. This is not a complete export of every Buy-in.info page or all months. In particular, the main calendar pagination and full December organizer views for several providers remain unavailable or only partially indexed. No claim of complete coverage through 2026-12-31 is made.

## Deployment
This audit records data reconciliation only. GitHub Actions, a fresh Pages artifact, generated organizer counters, and live detail pages must be verified separately after the data commit.
