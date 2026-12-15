# Buy-in.info-Abgleich – 15.12.2026

## Ergebnis
- Buy-in.info-Hauptkalender-Suchansicht: 22 konkret sichtbare Turnierzeilen für 15.12. (7) und 16.12.2026 (15); 22 eindeutige Turniere innerhalb dieses ausgewerteten Ausschnitts.
- Überschneidungen innerhalb des 15./16.12.-Ausschnitts: 0. Die alternative Such-/Home-Ansicht wiederholt mehrere dieser Zeilen und wurde nicht als zusätzliche Turniermenge gezählt.
- Ergänzend abgeglichene aktuelle Veranstalteransichten: Prestige Poker Dietlikon, Another Poker Basel, Capital Poker Club Bern, Grand Casino Luzern sowie HSOP. Die Filter-/Suchergebnisse zeigen konkrete Einträge mindestens bis 21.12.; deren Zeilen wurden nur als Cross-Check verwendet, nicht pauschal zur Hauptkalenderzahl addiert.
- Neue Turniere ergänzt: 0.
- Bestehende Datensätze korrigiert: 1 Titel.
- Dubletten bereinigt: 0.

## Quellenkonflikt und Korrektur
Der Datensatz 24Poker am 15.12.2026 um 19:00 mit Buy-in CHF 100+30 stand bisher als „24-Big Tuesday Poker 130er“ im Datenbestand. Die aktuelle Buy-in.info-Hauptkalenderansicht vom 15.12.2026 nennt für denselben Veranstalter, Termin, Startzeit und Buy-in den Titel „24-Big Spoerri Free Drinks all Night“:
https://buy-in.info/calendar

Die frühere Veranstalterübersicht hatte den abweichenden Titel „24-Big Tuesday Poker 130er“. Gemäss Quellenpriorität wurde der aktuelle Hauptkalendertitel übernommen. Datum, Uhrzeit und Buy-in wurden nicht verändert. Der Konflikt ist im source_note des Datensatzes dokumentiert.

## Datenbestand und Qualitätsprüfung
Alle neun Turnierdateien wurden direkt von main abgerufen und mit JSON.parse geprüft:
- data/01.json: 15
- data/02.json: 15
- data/03.json: 15
- data/04.json: 15
- data/05.json: 15
- data/06.json: 14
- data/07.json: 15
- data/08.json: 10
- data/09.json: 960
- Gesamt: 1.074 Turnierdatensätze

Ergebnis der dateiübergreifenden Prüfung:
- JSON-Syntax: 9/9 gültig
- Doppelte IDs: 0
- Doppelte Slugs: 0
- Semantische Dubletten (Datum, Veranstalter, normalisierter Titel, Uhrzeit, Buy-in): 0
- Fehlende Kernfelder (ID, Slug, Datum, Titel, Veranstalter, Zeit): 0
- Datensätze vom 15.12. bis 31.12.2026: 181
- Neue Turniere: 0
- Korrigierte Felder: 1 Titel
- Bereinigte Dubletten: 0

## Nicht erreichbare Quellen / Blocker
- https://buy-in.info/calendar?page=2: über den Webabruf nicht zugänglich.
- https://buy-in.info/calendar?date=2026-12-21: über den Webabruf nicht zugänglich.
- Direkte Organizer-Filter für Munot, 24Poker und House of Cards: über den Webabruf nicht zuverlässig direkt zu öffnen; Suchindex-Snippets sind ergänzend vorhanden.
- Der vollständige Hauptkalender und alle Anbieterfilter für 21.–31.12.2026 konnten in diesem Lauf nicht vollständig extrahiert werden.
- Es wird ausdrücklich keine vollständige Abdeckung bis 31.12.2026 behauptet.

## Commits
- Datenkorrektur Titel: [c9f1e6d](https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/c9f1e6daa36edbb1cb710bd26c036c9d3d6d0560).
- `last_checked` auf 2026-12-15 aktualisiert: [c67a7d9](https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/c67a7d9645395f349095eca06919f94690aa7b15).
- Tagesaudit angelegt: [61b4159](https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/61b415925c988f29ea66b077855115b3918bb02c); README aktualisiert: [43f00f5](https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/43f00f51654621981e4a31a727beeb41ad710ae8).
- Qualitätsworkflow [49489750696](https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/49489750696) und Pages-Deploy [49489750689](https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/49489750689) für den inhaltlichen Datencommit erfolgreich. Der letzte `last_checked`-Metadatencommit c67a7d9 kam nach dem Build; dafür wurde in diesem Lauf kein separater neuer Workflowlauf zurückgegeben.
- Keine unbelegten Turniere oder Uhrzeiten wurden erzeugt. Cash Games wurden ausgeschlossen.
