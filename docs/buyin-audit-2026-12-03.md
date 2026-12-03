# Buy-in.info-Tagesaudit – 03.12.2026

## Prüfumfang
Die aktuelle Hauptkalenderansicht https://buy-in.info/calendar wurde vollständig im verfügbaren Webabruf gelesen: 100 sichtbare Listing-Zeilen, vom 02.12. bis 11.12.2026. Darin waren 2 Cash-Game-Zeilen und 1 geschlossener Platzhalter; 97 gültige Turnierlistings. Die 97 gültigen Listings sind im Datenbestand vorhanden. Die Hauptansicht enthält keine sichtbare Überschneidung zwischen den Zeilen.

Zusätzliche direkte Filteraufrufe waren nicht zugänglich:
- https://buy-in.info/calendar?forganizer=554 (Pöstli)
- https://buy-in.info/calendar?forganizer=189 (Prestige)
- https://buy-in.info/calendar?forganizer=458 (Grand Casino Luzern)
- https://buy-in.info/calendar?date=2026-12-31

Die Kalenderansicht zeigt nur die ersten 100 Zeilen; Folgeseiten und die Monate 12.–31.12. konnten nicht vollständig extrahiert werden. Suchindex- und Drittquellen liefern einzelne Zusatztermine, ersetzen aber keinen vollständigen Buy-in.info-Kalenderexport.

## Korrektur
Pöstli Poker – Donschti Gämbler, 10.12.2026:
- Startzeit bisher: TBA
- Aktuelle Hauptkalenderansicht: 20:15
- Buy-in: CHF 65+15
- Variante/Turnierart: TBA, da nicht ausdrücklich genannt

Die Hauptkalenderansicht hat Vorrang vor der älteren Veranstalterübersicht https://buy-in.info/tournaments/554, die für diesen Termin keine Uhrzeit nennt. Kein Wochenmuster wurde verwendet.

## Offizielle Zusatzquelle / neuer Anbieter
Das Basler Poker Festival im Grand Casino Basel (03.–06.12.) wurde ergänzend gegen Pokeye und Hendon Mob kontrolliert. Diese Festival-Turniere sind im Datenbestand bereits vorhanden; sie wurden nicht als Buy-in.info-Hauptkalender-Listings gezählt. Pokeye: https://www.pokeye.gg/en/festival/basler-poker-festival-3-6-decembre-2026 ; Hendon Mob: https://pokerdb.thehendonmob.com/festival.php?a=r&n=72431

## Bestand und Datenqualität
- Turnierdatensätze gesamt: 1011
- Zeitraum 03.–31.12.2026: 288
- Dateien: data/01.json 15; data/02.json 15; data/03.json 15; data/04.json 15; data/05.json 15; data/06.json 14; data/07.json 15; data/08.json 10; data/09.json 897
- JSON-Syntaxfehler: 0
- doppelte IDs: 0
- doppelte Slugs: 0
- identische semantische Events (Datum/Veranstalter/Titel/Zeit/Buy-in): 0
- ungültige Datums-/Zeitformate: 0
- fehlende Kernfelder: 0
- Dubletten bereinigt: 0

## Tagesergebnis
- Buy-in.info-Hauptkalender-Ansichtszeilen: 100
- gültige Turnierlistings: 97
- ausgeschlossene Cash Games: 2
- ausgeschlossene geschlossene Platzhalter: 1
- eindeutige Turniere aus der Hauptansicht: 97
- fehlende Turniere ergänzt: 0
- bestehende Felder korrigiert: 1 (Startzeit)
- neue Datensätze: 0

## Einschränkungen
Keine vollständige Abdeckung bis 31.12. behauptet. Insbesondere fehlen eine erfolgreiche Extraktion der Hauptkalender-Folgeseiten und vollständige aktuelle Filteransichten für die oben genannten Veranstalter. Die Datumsbereiche 12.–31.12. sind nicht vollständig durch die aktuelle Hauptansicht prüfbar.


## GitHub Actions / Pages-Nachprüfung (08:18 CET)

Datencommit: b9c3914ff19b27b54db234a08817d46e1f0d274c.
- Tournament Data Quality Report: Run 47056979461, SUCCESS.
- Generate and deploy tournament pages: Run 47056979745, SUCCESS.
- Alle Deploy-Schritte einschliesslich Upload und Deploy-to-Pages abgeschlossen.

Tatsächliches Artefakt:
- Artifact ID: 15695645264
- SHA-256 ZIP: a49bbd2d2b0c04c2bb0884000fbec5f9bc4aac1e2244cbc465dac311b12fbcdc
- ZIP enthält artifact.tar; beide Ebenen wurden entpackt.
- 9 Turnier-JSON-Dateien, 2 Cash-Game-JSON-Dateien, 1.011 Turnierdatensätze.
- Die neun Turnier-JSON-Dateien stimmen bytegenau per Git-Blob-SHA mit den neun Dateien des Datencommits überein.
- 1.011 Turnierdetailseiten; 17 Veranstalterdetailseiten plus Veranstalterverzeichnis.
- 1.081 HTML-Dateien insgesamt; 1.077 Sitemap-URLs.
- Der korrigierte Datensatz Pöstli Donschti Gämbler (10.12.) steht im Artefakt mit 20:15 und CHF 65+15. Die Detailseite enthält Datum, Zeit und Buy-in korrekt.
- Veranstalterseiten-Zähler aus dem Artefakt stimmen mit den kommenden Datensätzen je Veranstalter überein; 17/17 geprüft.

Live-Verifikation:
- Direkte Live-Detailseite https://pokerturniere.helveticpoker.ch/turniere/poestli-poker-donschti-gambler-2026-12-10/ lieferte beim Crawler noch TBA statt 20:15.
- Live-Veranstalterseite https://pokerturniere.helveticpoker.ch/veranstalter/poestli-poker/ zeigt einen älteren Snapshot mit 28 kommenden Turnieren und Startzeit-TBA.
- Das Artefakt ist aktuell und korrekt; die öffentliche Crawler-Ansicht ist ein alter Cache-/Crawler-Stand. Die Live-Detailseite ist damit noch nicht synchronisiert.

## Finale Einschränkung
Die Buy-in.info-Hauptansicht ist auf 100 Zeilen bis 11.12. begrenzt. Die direkten Filteraufrufe für Pöstli, Prestige, Grand Casino Luzern und 31.12. waren nicht erreichbar. Eine vollständige Abdeckung aller Anbieter und Termine 12.–31.12. ist nicht bestätigt.
