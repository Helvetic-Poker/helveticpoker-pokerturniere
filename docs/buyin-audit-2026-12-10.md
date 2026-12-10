# Buy-in.info-Abgleich – 2026-12-10

## Ergebnis
- Buy-in.info-Hauptkalender geöffnet: 100 sichtbare Ansichtszeilen, vom 09.12. bis zum sichtbaren Teil des 17.12.2026.
- Die aktuelle Hauptansicht ab 10.12. enthält 11 Turnierzeilen am 10.12.; alle 11 sind bereits im Datenbestand vorhanden.
- Zusätzlich über Suchindex und Veranstalteransichten verifiziert: House of Cards Luzern listet am 11.12.2026 ausdrücklich „House of Cards - Lucky Friday Bounty“, 19:00, CHF 120+30+35. Dieser Datensatz fehlte und wurde ergänzt.
- Ergänzende Filter geprüft: Prestige (189), Grand Casino Luzern (458), Capital Poker Club (493), Another Poker Basel (226), Munot Poker (558), House of Cards (570).
- Geschlossene Platzhalter und Cash Games wurden nicht als Turniere übernommen.

## Änderung
- 1 Turnier ergänzt: House of Cards - Lucky Friday Bounty, 11.12.2026, 19:00, Gisikon, CHF 120+30+35. Variante TBA; Bounty aus dem Titel.
- Kein bestehender Datensatz korrigiert.
- Keine Dubletten bereinigt.
- Keine Daten aus wöchentlichen Mustern fortgeschrieben.

## Datenvalidierung
- 9 JSON-Dateien geprüft; 1.055 Turnierdatensätze insgesamt.
- Doppelte IDs, Slugs und semantisch identische Event-Tupel: 0.
- Ungültige Datums- und Zeitformate: 0.
- Der neue Datensatz besitzt einen stabilen Slug und eine Quellenangabe.

## Quellen- und Abdeckungsgrenzen
- Hauptkalender-Pagination endet im abgerufenen Snapshot nach 100 Zeilen (sichtbarer Bereich bis 17.12.); Folgeseite nicht abrufbar.
- Die Veranstalterfilter liefern zusätzliche Dezembertermine, sind aber teilweise ältere Suchindex-Snapshots und nicht vollständig mit der aktuellen Hauptansicht synchronisierbar.
- Für den Zeitraum 18.–31.12. sind mehrere Anbieterfilter nur teilweise über Suchindizes abrufbar; kein vollständiger Gesamtexport aller Schweizer Turniere.
- Bekannte geschlossene Platzhalter (z.B. Another Poker 24./25.12., Capital 24./25.12., Munot 24./25./31.12.) wurden nicht als Turniere übernommen.
- Vollständige Abdeckung bis 31.12.2026 wird ausdrücklich nicht behauptet.

## Relevante Quellen
- Hauptkalender: https://buy-in.info/calendar
- House of Cards aktuelle Kalenderzeile: https://buy-in.info/calendar (Suchindex-Auszug vom 10.12.2026)
- House of Cards Veranstalterübersicht: https://buy-in.info/tournaments/570
- Prestige: https://buy-in.info/calendar?forganizer=189
- Grand Casino Luzern: https://buy-in.info/calendar?forganizer=458
- Capital Poker Club: https://buy-in.info/calendar?forganizer=493
- Another Poker Basel: https://buy-in.info/calendar?forganizer=226
- Munot Poker: https://buy-in.info/tournaments/558

## GitHub Actions und Pages-Verifikation
- Datencommit: 2f84e351f2f5e5fd4adf929cc18cc67c5817a92f2 (neuer Slug ergänzt).
- Quality Report: SUCCESS, Run https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/48499026387.
- Pages Deploy: SUCCESS, Run https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/48499026473.
- Tatsächliches Artefakt: https://github.com/Helvetic-Poker/helveticpoker-pokerturniere/actions/runs/48499026473/artifacts/16380305408
- ZIP-SHA-256: 19445473f784b51abf7585d67ff656b02a43b070ebd7f3813322aef4ac3ef2b5.
- Artefakt entpackt: 9 Turnier-JSON-Dateien (1.055 Datensätze), 2 Cash-Game-JSON-Dateien, 1.055 Turnierdetailseiten, 15 Veranstalterseiten, 1.123 HTML-Dateien, 1.119 Sitemap-URLs.
- Neue Detailseite einzeln im Artefakt geprüft: `turniere/house-of-cards-lucky-friday-bounty-2026-12-11/index.html`; Datum 11.12.2026, 19:00, CHF 120 + 30 + 35.
- Veranstalterseite House of Cards zeigt 7 kommende Turniere und listet den neuen Termin.
- Live-Detailseite erfolgreich abgerufen: https://pokerturniere.helveticpoker.ch/turniere/house-of-cards-lucky-friday-bounty-2026-12-11/ (11.12.2026, 19:00, CHF 120 + 30 + 35).
- Die heute gelieferte aktuelle Kalender-Suchansicht enthält den House-of-Cards-Termin am 11.12.; der separat geöffnete HTML-Hauptkalender-Snapshot (Crawl vom Vortag) liess ihn noch aus. Wegen des jüngeren heutigen Hauptkalender-Suchergebnisses wurde die neuere Ansicht verwendet; Cache-/Index-Differenz dokumentiert.
