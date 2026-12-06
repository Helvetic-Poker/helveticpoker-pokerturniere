# Buy-in.info-Abgleich – 06.12.2026

## Quellenumfang
- Aktuelle Hauptkalenderansicht: https://buy-in.info/calendar
- Abruf: 06.12.2026 (Europe/Zurich)
- Sichtbare Zeilen: 100 (05.12.2026 bis zu einem unvollständigen Ausschnitt des 13.12.2026).
- Sichtbare Zeilen ab heute: 90; davon 3 Cash-Game-Zeilen und 1 geschlossener Platzhalter; 86 aktive Turnierlistings.
- Die Ansicht liefert keinen Beleg für Monate nach dem 13.12.

## Korrekturen anhand der aktuellen Hauptkalenderansicht
1. **Airfield Pokerclub Interlaken, 06.12.2026 13:00**: Titel `Chlouse Trophy`, Buy-in `Freeroll`. Die bisherige Datenfassung führte `Chlouse Trophy / Triplestack Freezout` und CHF 50+20 aus einer älteren offiziellen Pokerhelden-Programmquelle. Die aktuelle Buy-in.info-Hauptkalenderzeile hat gemäss Quellenpriorität Vorrang. Variante bleibt TBA.
2. **Kartenfreunde Wynental, 06.12.2026 15:00**: Titel auf `NL Holdem Turnier` korrigiert. Die vorherige Fassung `Sunday Chillout` beruhte auf einer älteren Suchindex-/Ansicht. Buy-in CHF 100+30 und Datum/Uhrzeit bleiben gemäss aktueller Hauptkalenderansicht.
Es wurden heute keine neuen Turnierdatensätze hinzugefügt; beide Veranstaltungen waren bereits vorhanden und wurden korrigiert. Keine Termine wurden aus Wochenmustern abgeleitet.

## Datenbestand und Validierung
Alle neun Dateien data/01.json bis data/09.json wurden erneut von main gelesen und als JSON geparst.

| Datei | Datensätze |
|---|---:|
| 01.json | 15 |
| 02.json | 15 |
| 03.json | 15 |
| 04.json | 15 |
| 05.json | 15 |
| 06.json | 14 |
| 07.json | 15 |
| 08.json | 10 |
| 09.json | 930 |
| **Total** | **1.044** |

- JSON-Syntax: 9/9 gültig
- Doppelte IDs: 0
- Doppelte Slugs: 0
- Fehlende Kernfelder: 0
- Neue Turniere: 0
- Bestehende Datensätze korrigiert: 2
- Dubletten bereinigt: 0

## Commit und Deployment
- Commit: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/commit/965db6b54a53cb678ffc69a2063fa0bea90c1dd9
- Quality workflow: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/47621373789 – SUCCESS
- Pages workflow: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/47621373817 – SUCCESS
- Pages-Artefakt: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/47621373817/artifacts/15975347638
- Artefakt-Digest: sha256:f528fe7c42250ea3b0b2f690b020c09aa5532590b95177f1e9b9b6cb5c4b92bb
- ZIP heruntergeladen und TAR entpackt/geprüft: 9 Turnier-JSON-Dateien, 1.044 Datensätze, 1.044 Turnierdetail-Verzeichnisse, 16 Veranstalterverzeichnisse.
- Beide geänderten Detailseiten im Artefakt geprüft; Chlouse Trophy zeigt 06.12.2026, 13:00, Freeroll; Kartenfreunde Wynental zeigt NL Holdem Turnier, 06.12.2026, 15:00, CHF 100+30.
- Öffentlicher Live-Abruf: Chlouse Trophy erfolgreich verifiziert: https://pokerturniere.helveticpoker.ch/turniere/pokerhelden-chlouse-trophy-triplestack-freezout-wilderswil-2026-12-06/. Kartenfreunde-Detailseite war über den Webabruf nicht erreichbar; Artefaktinhalt ist korrekt.

## Blocker / Abdeckungsgrenze
- Die Hauptkalenderansicht endet im verfügbaren Abruf bei den ersten Zeilen des 13.12.2026 (100-Zeilen-Begrenzung).
- Direkte Versuche mit ?date=2026-12-13, ?startdate=2026-12-13, ?from=2026-12-13 und ?page=2 waren über den Webabruf nicht erreichbar.
- Vollständige Veranstalterfilter, Folgeseiten und Monatsansichten für 13.12.–31.12.2026 konnten in diesem Lauf nicht vollständig extrahiert werden.
- Es wird ausdrücklich keine vollständige Buy-in.info-Abdeckung bis 31.12.2026 behauptet.
