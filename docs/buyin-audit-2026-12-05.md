# Buy-in.info-Abgleich – 05.12.2026

## Ergebnis

- Buy-in.info-Hauptkalender: 100 sichtbare Ansichtszeilen (04.12.–12.12.2026).
- Für den Prüfzeitraum ab 05.12.: 85 Ansichtszeilen.
- Davon 2 Cash-Game-Zeilen und 1 geschlossener Platzhalter ausgeschlossen: 82 aktive Turnierlistings.
- Überschneidungen innerhalb dieser Hauptkalenderansicht: 0; eindeutige aktive Turniere: 82.
- Fehlende Turniere ergänzt: 2.
- Bestehende Datensätze korrigiert: 0.
- Dubletten bereinigt: 0.
- Turnierbestand danach: 1.044 Datensätze in neun JSON-Dateien.

## Ergänzte Turniere

| Datum | Zeit | Veranstalter | Titel | Ort | Buy-in |
|---|---:|---|---|---|---:|
| 06.12.2026 | 15:00 | STATION Poker Club | Sunday Friends | Biel/Bienne | CHF 75 + 25 |
| 06.12.2026 | 15:00 | Kartenfreunde Wynental | Sunday Chillout | Gränichen | CHF 100 + 30 |

Quellen:
- https://buy-in.info/calendar – aktuelle Hauptkalenderzeilen vom 06.12.2026.
- https://buy-in.info/tournament/118172 – STATION-Veranstalterdetailübersicht; der konkrete Sonntagseintrag ist dort ebenfalls aufgeführt.
- https://www.graenichen.ch/de/vereinsverzeichnis/index.php?viewMode=a_z – Gemeinde Gränichen bestätigt Kartenfreunde Wynental an der Mitteldorfstrasse 42C, 5722 Gränichen.

Bei Kartenfreunde Wynental weicht ein älterer Such-/Filterabzug mit „NL Holdem Turnier“ vom aktuellen Hauptkalendertitel „Sunday Chillout“ ab. Verwendet wurde gemäss Quellenpriorität der aktuelle Hauptkalender. Variante und Turnierart bleiben TBA. Auch bei Sunday Friends wurden Variante und Turnierart nicht aus anderen Sonntagsdatensätzen übernommen, sondern TBA belassen.

## Datenqualität

| Datei | Datensätze |
|---|---:|
| data/01.json | 15 |
| data/02.json | 15 |
| data/03.json | 15 |
| data/04.json | 15 |
| data/05.json | 15 |
| data/06.json | 14 |
| data/07.json | 15 |
| data/08.json | 10 |
| data/09.json | 930 |
| **Gesamt** | **1.044** |

Alle neun Dateien wurden erneut geparst. Keine doppelten IDs, Slugs oder semantischen Events (Datum + Veranstalter + Titel + Uhrzeit + Buy-in). Keine fehlenden Kernfelder oder ungültigen Datums-/Zeitformate.

## Automatisierte Prüfungen und Pages

- Quality workflow: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/47496043738 – SUCCESS.
- Pages workflow: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/47496043758 – SUCCESS.
- Commit: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/09fff1f836d7b792df8ce7c2ae9d4aa117188ad8
- Pages-Artefakt: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/47496043758/artifacts/15923091163
- Heruntergeladenes ZIP SHA-256: `d38c389ea1203432ccea067e5fece6db4d0dd5076fa1b65dfb07b9ec6c0b4045`.
- Artefakt enthält neun Turnier-JSON-Dateien mit insgesamt 1.044 Datensätzen, zwei Cash-Game-JSON-Dateien und 1.044 Turnierdetailseiten.
- 17 Veranstalterdetailseiten im Artefakt.
- Beide neu erzeugten Turnierdetailseiten wurden auf Datum, Startzeit und Buy-in geprüft.

## Offene Blocker / keine Vollständigkeitsbehauptung

Die Hauptkalenderansicht endet in der aktuell erreichbaren Darstellung am 12.12.2026 und enthält nur 100 Zeilen. Der Kalender-Folgelink „…“, ein `?page=2`-Versuch sowie direkte Parameter `?date=2026-12-13` und `?startdate=2026-12-13` waren über den Webabruf nicht zugänglich. Die Hauptkalenderabdeckung vom 13.12. bis 31.12.2026 ist damit nicht bestätigt.

Direkte Veranstalterfilter sind über den Abruf ebenfalls nicht zuverlässig zugänglich. Suchindex-Treffer liefern zusätzliche einzelne Ansichten, sind aber kein vollständiger Ersatz für die aktuelle Hauptkalender- und Veranstalterübersicht. Für den 13.–31.12. bleiben daher weitere datierte Veranstalter-/Filteransichten offen. Es wird keine vollständige Abdeckung aller Schweizer Buy-in.info-Turniere bis 31.12.2026 behauptet.

## Live-Verifikation

Das tatsächlich erzeugte Pages-Artefakt wurde heruntergeladen und entpackt. Beide neuen Seiten existieren und enthalten:
- STATION Poker Club – Sunday Friends, 06.12.2026, 15:00, CHF 75 + 25.
- Kartenfreunde Wynental – Sunday Chillout, 06.12.2026, 15:00, CHF 100 + 30.

Die Live-Website wurde nach dem Deploy separat aufgerufen; ein erfolgreicher frischer HTTP-/Crawler-Nachweis für beide neuen Detailseiten lag in diesem Lauf nicht vor. Artefaktprüfung und Live-Verifikation sind daher getrennt zu betrachten.
