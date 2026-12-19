# Buy-in.info-Abgleich – 2026-12-19

## Quellen und Umfang
- Hauptkalender: https://buy-in.info/calendar (am 19.12.2026 abgerufen; aktuelle Kalenderansicht enthält konkrete Einträge ab 18.12. und Folgetage).
- Such-/Filteransicht: https://buy-in.info/calendar?origin=searchch
- Capital: https://buy-in.info/calendar?forganizer=493
- Prestige: https://buy-in.info/calendar?forganizer=189
- Another Poker: https://buy-in.info/calendar?forganizer=226
- House of Cards: https://buy-in.info/calendar?buy-in-promo-id=308&forganizer=570
- Grand Casino Luzern: https://buy-in.info/calendar?forganizer=458
- Detail-/Veranstalterseite Prestige (für Format-/Standortkontext): https://buy-in.info/tournament/118112

## Ergebnis des Abgleichs
Der Hauptkalender-Suchauszug vom 19.12. liefert für den 19.–21.12. konkrete Turnierzeilen. Die geprüften Veranstalterfilter liefern zusätzliche Listings bis 30.12. Die Filterzeilen überschneiden sich mit dem Hauptkalender; sie wurden nicht als zusätzliche eindeutige Events gezählt. Cash Games und ausdrücklich geschlossene Feiertags-Platzhalter wurden ausgeschlossen.

### Korrekturen
Drei vorhandene Datensätze in `data/09.json` hatten TBA, obwohl die aktuelle Hauptkalenderansicht ausdrücklich eine Uhrzeit nennt:
- 24Poker – Kristinas Super Stack 150K, 2026-12-20: TBA → 15:00, CHF 100+30.
- Pöstli Poker – Texas Time, 2026-12-20: TBA → 15:00, CHF 50+10.
- Pöstli Poker – Pokemon, 2026-12-21: TBA → 19:30, CHF 20+10.

Quellenpriorität: Die aktuelle datierte Hauptkalenderansicht hat Vorrang vor älteren Veranstalter-Detailübersichten, die für diese konkreten Zeilen keine Startzeit ausweisen. Es wurden keine Uhrzeiten aus Wochenmustern abgeleitet.

### Neue Turniere / weitere Korrekturen
Beim Abgleich der aktuell auslesbaren Hauptkalenderzeilen 19.–23.12. sowie der ergänzenden Veranstalterfilter wurden keine sicher fehlenden Turniere identifiziert, die nicht bereits in den neun JSON-Dateien enthalten waren. Keine Datensätze wurden aufgrund eines blossen Musters erzeugt oder gelöscht.

## Repository-Qualitätsprüfung vor/nach Änderung
Vor Änderung wurden alle neun Dateien auf `main` geladen und geparst:
- data/01.json: 15
- data/02.json: 15
- data/03.json: 15
- data/04.json: 15
- data/05.json: 15
- data/06.json: 14
- data/07.json: 15
- data/08.json: 10
- data/09.json: 978
- Gesamt: 1.092

Vor Änderung: keine doppelten IDs, keine doppelten Slugs, keine doppelten semantischen Schlüssel (Datum, Uhrzeit, Veranstalter, normalisierter Titel, Buy-in) und keine fehlenden Kernfelder. Die drei Änderungen betreffen nur die Startzeit, `last_checked` und Quellenhinweise.

## Einschränkungen
- Der Web-Suchabruf liefert aktuelle, aber ausschnittsweise Kalenderzeilen; eine vollständige maschinenlesbare Extraktion aller Seiten wurde nicht erreicht.
- Die Folgeseite `https://buy-in.info/calendar?page=2` ist im aktuellen Lauf nicht zuverlässig auslesbar.
- Die Hauptkalender-Suchergebnisse reichen nicht lückenlos bis 31.12.2026.
- Die Veranstalterfilter zeigen einzelne Anbieter bis 30.12.; nicht alle Schweizer Anbieter sind damit abgedeckt.
- Die House-of-Cards-Filteransicht ist als Suchindex älter; Einträge daraus wurden nicht als aktuellere Hauptkalenderdaten ausgegeben, soweit keine neue datierte Zeile vorlag.
- Die Live-Website und das Pages-Artefakt müssen nach dem GitHub-Workflow separat geprüft werden.

**Abdeckungsstatus: unvollständig.** Es wird ausdrücklich keine vollständige Abdeckung aller Schweizer Buy-in.info-Turniere bis 31.12.2026 behauptet.


## Deployment- und Artefaktprüfung (nachgelagert)
- Datencommit: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/fe95900d6f3c28b5e0a51f10132fff5d2b46a0b2
- Pages-Workflow: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/50458511398 — SUCCESS.
- Job-Schritte: Seitengenerierung, Upload des Pages-Artefakts und Deploy jeweils SUCCESS.
- Artefakt-ID: 17298370261; ZIP heruntergeladen und TAR entpackt.
- SHA-256 des ZIP: 59d5ead8cf8cd572e352ecb0739e04300bafc8363935f91f1034b409fead5958
- Artefakt enthält 9 Turnier-JSON-Dateien, 2 Cash-Game-JSON-Dateien, 1.092 Turnierdatensätze, 1.092 Turnierdetailseiten und 17 Veranstalterdetailseiten.
- Alle drei korrigierten Turnierdetailseiten im Artefakt einzeln geprüft; Startzeiten und Buy-ins stimmen mit den JSON-Daten überein.
- Artefaktweite Prüfung: 1.092 Einträge, 1.092 eindeutige IDs, 1.092 eindeutige Slugs, 1.092 eindeutige semantische Schlüssel.
- Öffentliche Startseite zeigt den 19.12.-Datenstand. Die öffentlichen Detailseiten für die drei korrigierten Termine liefern im Web-Crawler noch den älteren Cache-Stand mit TBA. Artefakt und Live-Crawler sind deshalb getrennt zu bewerten.
