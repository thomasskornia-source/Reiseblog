# Gewinnspiele – täglicher Ablauf

Seite `gewinnspiele.html`, Streifen `#gw-bar` auf `index.html` (unter dem Welterbe), Daten `data/gewinnspiele.json`.
Täglich ab 06:00 deutsche Zeit per geplanter Aufgabe (Thomas, 29.11.2026).

## Regeln (Thomas, 29.11.2026)
- Nur Gewinne **ab 100 €**: Auto, PS5, Xbox Series X, GTA 6, Geld, Reise, Hotelübernachtungen, dazu Online-**Adventskalender** (1.–24.12.) mit solchen Preisen.
- Xbox/GTA 6/Hotel ergänzt (Andrea, 13.12.2026). GTA 6 zusammen mit Konsole → `gta`.
- Nur seriöse Veranstalter (Marken, Händler, Sender, Verlage, Reiseanbieter). **Nicht aufnehmen**: Pflicht zu Handynummer/SMS-Code,
  Kontodaten, Konto-Eröffnung bei Banken, Abos, Gewinnspiel-Vermittler mit Pflicht-Werbeeinwilligung für viele Sponsoren
  (z. B. BurdaDirect-Tiguan, GewinnArena).
- `url` = **direkte Teilnahmeseite des Veranstalters**, nie ein Aggregator-Link. Link vorher per WebFetch prüfen.
- `loesung` nur, wenn es eine Frage gibt und die Antwort belegt ist (Veranstalterseite oder zwei Quellen). Sonst weglassen.
- Kauf nötig (Kassenbon, Code)? Im `hinweis` sagen. App nötig? Auch.

- Seite und Startseiten-Streifen zeigen nur **laufende** Spiele: `bis` ≥ heute und `start` ≤ heute. Künftige Spiele mit `start` eintragen, sie erscheinen dann automatisch am Starttag.

## Schritte
1. Repo mit Schreibrecht verfügbar machen (`add_repo`, `access: push`), flach klonen.
2. `data/gewinnspiele.json` lesen. `stand` schon heute? Dann nichts tun.
3. Abgelaufene Einträge (`bis` < heute) löschen.
4. Neue Gewinnspiele suchen (WebSearch, mehrere Abfragen): Auto, PS5, Xbox Series X, GTA 6, Geld/Bargeld, Reise, Hotelübernachtung, im Dezember Adventskalender.
   Fundstellen u. a. 12gewinn.de, 4kleeblatt.de, gewinnspiele-markt.de, kostenlos.de, adventskalender-welt.com –
   dort nur finden, Angaben und Link beim Veranstalter prüfen. Keine Doppelten (gleicher Veranstalter + Preis).
5. Adventskalender, 1.–24.12.: Tagesfrage und Lösung des heutigen Türchens recherchieren (z. B. adventskalender-gewinnspiele.at)
   und als `"tag": {"datum": "YYYY-MM-DD", "frage": "…", "loesung": "…"}` am Eintrag setzen (ersetzt den Vortag).
6. Eintrag-Format:
   ```json
   {"id": "slug", "art": "auto|ps5|xbox|gta|geld|reise|hotel|advent", "preisart": "nur bei advent: auto|ps5|xbox|gta|geld|reise|hotel",
    "titel": "…", "veranstalter": "…", "wert": 500, "start": "YYYY-MM-DD (optional)", "bis": "YYYY-MM-DD",
    "url": "https://…", "frage": "…", "loesung": "…", "hinweis": "kurz: was man angeben muss", "neu": "YYYY-MM-DD"}
   ```
   `neu` = Tag der Aufnahme (der Streifen zeigt neue Spiele). Zahlen mit geschütztem Leerzeichen vor „€“.
7. `stand` auf heute, JSON prüfen (`python3 -m json.tool`), committen („Gewinnspiele: N neu, M abgelaufen“), pushen.
8. Kurz berichten: was neu, was bald endet.

Bei Fehlern nichts halb Fertiges pushen, Fehler klar melden.
