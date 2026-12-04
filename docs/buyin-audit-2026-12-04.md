# Buy-in.info-Tagesaudit – 04.12.2026

## Prüfumfang und Hauptkalender
Aktuelle Buy-in.info-Hauptkalenderansicht: https://buy-in.info/calendar (abgerufen 04.12.2026; Webansicht: https://buy-in.info/calendar).
Der sichtbare Hauptkalender enthält 100 Ansichtszeilen vom 02.12. bis 11.12.2026. Davon sind 2 Cash-Game-Zeilen und 1 geschlossener Platzhalter; 97 gültige Turnierlistings. Die 100-Zeilen-Ansicht endet mit einer „…“-Navigation; Folgeseiten wurden im verfügbaren Abruf nicht vollständig extrahiert. Daher keine Vollständigkeitsbehauptung für den Gesamtzeitraum.

## Ergänzte fehlende Turniere
1. STATION Poker Club – THE CRAZY 8’S, 04.12.2026, 20:00, CHF 80+20. Hauptkalenderzeile ausdrücklich vorhanden. Stadt Biel/Bienne aus vorhandenen datierten STATION-Datensätzen übernommen; Variante und Turnierart nicht genannt, deshalb TBA.
2. Another Poker Basel – 28 zusätzliche einzeln datierte Einträge aus der aktuellen Veranstalter-Kalenderansicht https://buy-in.info/calendar?forganizer=226 (abgerufen 04.12.2026). Daten, Startzeiten, Titel und Buy-ins wurden exakt aus den Zeilen übernommen. Dazu gehören die Einträge 07.12., 09.–10.12., 12.–14.12., 16.–17.12. und 21.–27.12.2026. Varianten/Turnierarten nur gesetzt, wenn sie im Titel ausdrücklich genannt sind; sonst TBA.
3. Bereits im vorangegangenen Commit hinzugefügt: Another Poker Basel – Funny Mystery Bounty (29.12., 19:00, CHF 80+70+35), Small Fish (29.12., 19:30, CHF 50+20) und New Year Closing (30.12., 19:00, CHF 100+30), ebenfalls aus der aktuellen Veranstalteransicht.

Keine Termine wurden aus Wochenmustern abgeleitet.

## Widerspruch / geschlossener Termin
Ein älterer „Weitere Turniere“-Tabellenabzug der Detailseite führte Another Poker Basel – Friday Night Poker XXL am 25.12.2026, CHF 100+30. Die aktuelle gefilterte Hauptkalender-/Veranstalteransicht https://buy-in.info/calendar?forganizer=226 führt für 25.12. ausdrücklich „Merry Christmas - Wir sind geschlossen“, Freeroll, 0/0. Die aktuelle Pokeye-Veranstalterübersicht bestätigt ebenfalls die Schliessung am 25.12.: https://pokeye.gg/en/casino/another-poker-basel. Entsprechend der Quellenpriorität wurde der veraltete Friday-Night-Datensatz aus dem Turnierbestand entfernt; der Konflikt ist hier dokumentiert. Der geschlossene Platzhalter wurde nicht als Turnier übernommen.

## Zahlen
- Hauptkalender-Ansichtszeilen: 100
- Hauptkalender gültige Turnierlistings: 97 (2 Cash Games und 1 geschlossener Platzhalter ausgeschlossen)
- Eindeutige Turniere innerhalb der sichtbaren Hauptansicht: 97
- Zusätzliche Veranstalteransicht Another Poker Basel: aktuelle Datumszeilen geprüft; wegen Überschneidungen nicht zu den Hauptkalenderzahlen addiert
- Fehlende Turniere ergänzt: 32 (1 STATION + 3 Another Poker 29./30.12. + 28 Another Poker 07.–27.12.)
- Bestehende Felder korrigiert: 0
- Veralteter/konfligierender Turnierdatensatz entfernt: 1 (Another Poker Basel, 25.12.; aktuelle Kalenderansicht und Veranstalterquelle zeigen geschlossen)
- Dubletten bereinigt: 0

## Datenqualität nach Änderungen
Alle neun data/*.json-Dateien erneut aus main abgerufen und geparst:
- data/01.json 15
- data/02.json 15
- data/03.json 15
- data/04.json 15
- data/05.json 15
- data/06.json 14
- data/07.json 15
- data/08.json 10
- data/09.json 928
- Gesamt: 1.042 Turnierdatensätze
- JSON-Syntaxfehler: 0
- doppelte IDs: 0
- doppelte Slugs: 0
- semantische Dubletten (Datum/Veranstalter/Titel/Zeit/Buy-in): 0
- fehlende Kernfelder: 0

## Commits
- STATION Poker Club: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/a53bf6f39242b0a64a69f22b1a253ca743b28784
- Another Poker Basel 29./30.12.: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/51e5dd8e50cd24baffb9fc0b6c81b02c9bcd461a
- vollständige Veranstalterabgleich-Korrektur: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/51340ef3ab55d01eeb6c7a69bd25d2fd35446d48

## GitHub Actions / Pages
- Tournament data quality report: Run 47292149836 – SUCCESS.
- Generate and deploy tournament pages: Run 47292149842 – SUCCESS.
- Deploy-Job und Schritte: Generate tournament pages, Upload GitHub Pages artifact und Deploy to GitHub Pages – SUCCESS.
- Pages-Artefakt: ID 15820138110, ZIP SHA-256 e7f2e8b0221712be4568ad279cdadfcf42ebb2e0e92776d1d700ce3ba3d45539.
- Tatsächlich heruntergeladenes ZIP und enthaltenes artifact.tar geprüft.
- Artefakt enthält neun Turnier-JSON-Dateien mit insgesamt 1.042 Datensätzen, 17 Veranstalterseiten und 1.042 Turnierdetailseiten.
- Keine doppelten IDs/Slugs im Artefakt.
- Alle 32 in diesem Abgleich neu hinzugefügten Turnierdetailseiten sind im Artefakt vorhanden; Datum, Startzeit und Buy-in wurden auf allen 32 Seiten gegen den jeweiligen JSON-Datensatz geprüft.

## Live-Verifikation und Blocker
Die öffentliche Websuche liefert weiterhin einen älteren Cache-Snapshot: Basel-Seite zeigt 20 kommende Turniere, darunter das überholte Friday Night Poker XXL am 25.12.; der Stand passt nicht zum aktuellen Artefakt und nicht zur aktuellen Buy-in.info-Schliessungsanzeige. Die neue STATION-Detailseite und eine neue Another-Detailseite waren beim direkten Webabruf nicht erreichbar. Damit ist Live-Synchronität nicht bestätigt; Artefakt und öffentlicher Cache sind ausdrücklich zu unterscheiden.

Tatsächliche Artefaktprüfung (ZIP SHA-256 e7f2e8b0221712be4568ad279cdadfcf42ebb2e0e92776d1d700ce3ba3d45539): 9 Turnier-JSON-Dateien, 1.042 Turnierdatensätze, 17 Veranstalterseiten, 1.042 Turnierdetailseiten; neue Seiten enthalten Datum, Startzeit und Buy-in. Der STATION-Turnierdatensatz und die Detailseite sind enthalten; eine separate STATION-Veranstalterseite wurde im Artefakt nicht gefunden.

Nicht vollständig ausgelesen:
- Buy-in.info-Hauptkalender-Folgeseiten hinter „…“; die sichtbare Hauptansicht endet am 11.12.2026.
- Noch nicht alle Schweizer Veranstalterfilter und alle Einträge bis 31.12.2026 einzeln kontrolliert (insbesondere kleinere Clubs/Veranstalter ausserhalb der heute geöffneten Filter).
- Deshalb keine vollständige Abdeckungsbehauptung für 04.–31.12.2026.
