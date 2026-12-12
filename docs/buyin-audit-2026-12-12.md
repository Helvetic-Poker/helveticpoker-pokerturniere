# Buy-in.info-Abgleich – 2026-12-12

## Quellen und Umfang
- Hauptkalender: https://buy-in.info/calendar
- Geöffnete Hauptkalenderansicht: 100 Zeilen, 2026-12-11 bis 2026-12-18 (18.12. nur teilweise).
- Zeilen ab 2026-12-12: 86; davon 1 Cash Game ausgeschlossen = 85 aktive Turnierlistings.
- Doppelte Zeilen innerhalb dieses sichtbaren Ausschnitts: 0.
- Ergänzend: Veranstalteransicht Another Poker https://buy-in.info/calendar?forganizer=226 sowie Prestige https://buy-in.info/calendar?forganizer=189; Suchindexansicht https://buy-in.info/calendar?origin=searchch.
- Cash Games wurden ausgeschlossen. Geschlossene Feiertags-Platzhalter werden nicht als Turniere angelegt.

## Änderungen
Neu ergänzt:
1. STATION Poker Club – Sunday Friends, 2026-12-13 15:00, Biel/Bienne, CHF 75+25. Variante/Turnierart TBA.
2. HSOP Helvetic Series of Poker – HSOP FREEZEOUT MYSTERY BOUNTY TURNIER, 2026-12-18 19:00, Zizers, CHF 150+50+40. Freezeout/Mystery Bounty ausdrücklich im Titel; Variante TBA.

Korrigiert:
- Airfield Pokerclub Interlaken, 2026-12-18: Titel/Veranstalter an die aktuelle Hauptkalenderansicht angepasst auf “Pokerseries Cup Season 2” / “Airfield Pokerclub Interlaken”; 19:00, CHF 90+10+30.
- Pöstli Poker, 2026-12-17 Donschti Gämbler: 20:15.
- Munot Poker, 2026-12-17 NEW 100ER THURSDAY: 19:00.
- Munot Poker, 2026-12-18 NEW TIME TURNIER NLH/PLO: 19:30.
- FOIF DRÜ, 2026-12-18 Crazy Friday: 19:30.
- Pöstli Poker, 2026-12-18 Friti-Bounty: 20:00.

Keine Termine wurden aus Wochenmustern abgeleitet. Unbelegte Varianten bleiben TBA. Der aktuelle Hauptkalender hat bei Titel-/Zeitkonflikten Vorrang vor älteren Detailseiten- oder Suchindex-Snapshots.

## Datenprüfung
- Alle neun data/*.json-Dateien vor Änderung abgerufen.
- Vorher: 1.058 Datensätze; 0 doppelte IDs und 0 doppelte Slugs.
- data/09.json nach Änderung: 946 Datensätze; Gesamtbestand nach Änderung: 1.060.
- Neue Datensätze sind mit Quellenhinweisen versehen.
- Die vollständige semantische Prüfung und JSON-Validierung wird nach dem Commit/Workflow erneut ausgewertet.

## Blocker
- Hauptkalender liefert nur 100 sichtbare Zeilen; der Ausschnitt endet am 18.12. und der 18.12. ist unvollständig.
- Pagination/Folgeseiten und vollständige Monats-/Veranstalterfilter bis 31.12.2026 konnten in diesem Lauf nicht vollständig extrahiert werden.
- Die Einträge vom 19.–31.12. sind deshalb nicht als vollständig geprüft zu betrachten.
- Der vollständige Kalenderexport aller Schweizer Anbieter ist nicht nachgewiesen.

**Keine Vollständigkeitsbehauptung:** Die Abdeckung bis 31.12.2026 bleibt offen.

## Nachprüfung Veranstalterfilter Prestige Poker (12.12.2026)
Die aktuelle Veranstalteransicht https://buy-in.info/calendar?forganizer=189 lieferte zusätzlich drei explizite, im Bestand fehlende Einzeltermine:
- 26.12.2026, 17:00, Freeroll - 17:00. 2x 245er PP Ticket, CHF 0+25.
- 28.12.2026, 18:00, Monthly NLH Freezeout 250er, CHF 250+45.
- 28.12.2026, 20:30, Monday 28. Dez 50er, CHF 50+20.

Diese drei Einträge wurden ebenfalls in data/09.json ergänzt. Variante/Turnierart bleiben nur dort TBA, wo der Veranstaltereintrag keine Angabe macht. Gesamtänderung dieses Laufs: 5 neue Turniere, 5 Startzeitkorrekturen und 1 Titel-/Veranstalterkorrektur.

## Nachprüfung Capital Poker Club
Die aktuelle Capital-Veranstalterdetailübersicht https://buy-in.info/tournament/117602 listet zusätzlich für Mo 28.12.2026 CPC MONSTERSTACK MONDAY 65+20.-, CHF 65+20. Der konkrete Termin wurde ergänzt; Start 19:00 aus der expliziten Veranstalterterminzeile.
