# Buy-in.info-Abgleich – 29.11.2026

## Quellen und Umfang
- Hauptkalender: https://buy-in.info/calendar
- Aktueller Suchindex-Ausschnitt mit konkreten Listings vom 29.11. bis 05.12.: https://buy-in.info/calendar
- Zweiter datumsbezogener Ausschnitt mit Listings vom 30.11. bis 07.12.: https://buy-in.info/calendar
- Grand Casino Luzern Veranstalterübersicht: https://buy-in.info/club/458
- Prestige Poker-News/Turnierhinweis vom 29.11.: https://buy-in.info/news/5329/Sunday%2BDeep%2B-%2B15%3A00

Die aktuellen Kalender-Suchergebnisse zeigen für den 29.11. konkrete Turnierzeilen sowie weitere datierte Listings bis 07.12. Die Suchergebnisse sind Ausschnitte und kein vollständiger Export aller Kalenderseiten. Deshalb wird keine vollständige Gesamtzahl aller Schweizer Buy-in.info-Turniere behauptet.

## Tagesabgleich
- 29.11.: 17 konkrete Turnierlistings in der aktuellen Kalenderansicht; alle 17 sind in den JSON-Dateien enthalten.
- Die aktuellen Kalender-Suchergebnis-Ausschnitte wurden für 30.11.–07.12. auf Datum, Veranstalter, Titel, Startzeit und Buy-in geprüft.
- Grand Casino Luzern: Veranstalterübersicht bis 12.12. eingesehen; Cash Games ausgeschlossen.
- Prestige: datierter Hinweis vom 29.11. bestätigt Sunday Deep um 15:00 und Sunday 50er um 19:00.
- Keine zusätzlichen Turniere wurden aus generischen Wochenmustern abgeleitet.

## Dublettenprüfung und Korrektur
Für den 05.12. war Pöstli Poker – High Roller zweimal vorhanden:
- kanonischer Datensatz `poestli-high-roller-2026-12-05`: 19:00, CHF 150+25
- redundanter Datensatz `poestli-poker-high-roller-2026-12-05`: TBA, CHF 150+25

Die aktuelle Buy-in.info-Hauptkalenderansicht nennt den Termin am 05.12. um 19:00. Der TBA-Datensatz wurde entfernt; der kanonische 19:00-Datensatz bleibt. Es handelt sich um eine Dublettenbereinigung, nicht um die Löschung einer eigenständigen Veranstaltung.

Die beiden Grand-Casino-Luzern-Satellites am 16. und 17.12. wurden nicht zusammengeführt: jeweils unterschiedliche Startzeiten (13:15/19:00) und Buy-ins (CHF 125/180), also unterschiedliche Veranstaltungen.

Zusätzliche Feldkorrektur: Airfield Pokerclub Interlaken – Pokerseries Cup Season 2 am 04.12. wurde von 19:55 auf 19:00 korrigiert und der Veranstaltername von „Pokerhelden / Airfield Poker Club“ auf „Airfield Pokerclub Interlaken“ vereinheitlicht. Die aktuelle Buy-in.info-Hauptkalender-Suchergebniszeile nennt ausdrücklich 04.12.2026, 19:00, CHF 90+10+30; die ältere offizielle Pokerhelden-Ansicht mit 19:55 wurde nachrangig behandelt.

## Bestand und Validierung
- Datensätze vor Bereinigung: 977
- Dubletten entfernt: 1
- Weitere Felder korrigiert: Airfield Pokerseries Cup am 04.12. (Start 19:00 statt 19:55; Veranstaltername gemäss aktuellem Buy-in.info-Hauptkalender)
- Datensätze nach Bereinigung: 976
- Verteilung: data/01.json: 15; data/02.json: 15; data/03.json: 15; data/04.json: 15; data/05.json: 15; data/06.json: 14; data/07.json: 15; data/08.json: 10; data/09.json: 862
- Zukünftige Datensätze 29.11.–31.12.: 297
- Doppelte IDs: 0
- Doppelte Slugs: 0
- Semantische Dubletten: 0; die zwei PCSM-Satellites je Tag sind wegen unterschiedlicher Startzeiten und Buy-ins eigenständige Events
- Fehlende Kernfelder (Datum/Titel/Veranstalter/Slug/Zeit): 0
- Pöstli High Roller am 05.12. verbleibend: 1

JSON-Syntax: alle neun Dateien erfolgreich geparst. Cash Games bleiben ausgeschlossen und in separaten Cash-Game-Dateien.

## Änderungen
- Datencommit: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/ca7a947a7bc47345f5dc76a4bc18db10f2fc216e
- Änderung: redundanten Pöstli-High-Roller-Datensatz entfernt; aktuelle 19:00-Angabe im kanonischen Datensatz beibehalten.

## Blocker
- Die Hauptkalender-Paginierung und die vollständige zweite Seite waren über die verfügbaren Suchausschnitte nicht vollständig auslesbar.
- Suchindex-Ausschnitte reichen bis 07.12., sind aber keine vollständigen Monatslisten.
- Für den Zeitraum 08.12.–31.12. sind nicht alle Veranstalterübersichten vollständig abrufbar. Die Grand-Casino-Übersicht ist nur ein Teilbereich.
- Neue Actions-Läufe und ein frisches Pages-Artefakt konnten in diesem Lauf nicht über die verfügbaren GitHub-Abfragen abgerufen werden. Die Live-Suchergebnisse zeigen die bereinigte Pöstli-High-Roller-Detailseite mit 19:00 Uhr; die Homepage-Suchergebnisansicht ist noch ein älterer Snapshot.

Keine vollständige Kalenderabdeckung bis 31.12.2026 behauptet.
