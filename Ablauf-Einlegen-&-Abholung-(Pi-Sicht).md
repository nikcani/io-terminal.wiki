## Artikel in die Packstation legen
Vorbedingung: Artikel-Status ist im Snipe IT "angefordert" oder "abgeholt", NFC Scanner aktiv
1. NFC Karte wird gelesen und ID in Snipe IT abgeglichen (Kunde oder Mitarbeiter) [Nachricht an Snipe IT, Nachricht von Snipe IT], NFC Scanner aus [Nachricht an ESP]
   * exception: keine Übereinstimmung -> Abbruch, NFC Scanner 
2. ESP start, über Buttons wird "Rückgabe" (bzw. "Hinterlegen") ausgewählt, Anzeige: Artikel scannen [Nachricht von ESP]
3. Pi-Kamera aktiviert, QR Codes werden gescannt, Pi-Kamera aus 
   * alternative: über Button Abbruch, Pi-Kamera aus, NFC Scanner aktiviert
4. Pi übermittelt, welche Fächer frei sind und wählt eines aus -> [Nachricht an ESP] Diode leuchtet, Verriegelung öffnen
   * alternative: auch hier Abbruchmöglichkeit?
5. Artikel werden hineingelegt, Fach geschlossen (verriegelt), Diode aus (Vertrauensbasis, ob Artikel wirklich hineingelegt) [Nachricht von ESP]
6. Pi(?) speichert für welchen Nutzer Artikel in welchem Fach hinterlegt [Nachricht an Snipe IT] [Nachricht an Pi]
7. Status für Artikel in Snipe IT auf "abholbereit" oder "rückgabebereit" geändert
8. Pi auf Anfang, aber gespeicherte Daten halten

## Artikel aus der Packstation holen
Vorbedingung: Artikel-Status ist im Snipe IT "abholbereit" oder "rückgabebereit", NFC Scanner aktiv
1. NFC Karte wird gelesen und ID in Snipe IT abgeglichen (Kunde oder Mitarbeiter) [Nachricht an Snipe IT, Nachricht von Snipe IT], NFC Scanner aus [Nachricht an ESP]
   * exception: keine Übereinstimmung -> Abbruch, NFC Scanner
2. ESP start, Über Buttons wird "Ausleihe" (bzw. "Rücknahme") ausgewählt [Nachricht von ESP]
3. Pi übermittelt, in welchem Fach sich Artikel für den Abholer befinden -> [Nachricht an ESP] Diode leuchtet, Verriegelung öffnen
   * alternative: auch hier Abbruchmöglichkeit?
4. Artikel werden herausgeholt, Fach geschlossen (verriegelt), Diode aus [Nachricht an Snipe IT] [Nachricht an Pi]
5. Status für Artikel in Snipe IT auf "abgeholt" oder "zurückgegeben" geändert
6. Pi auf Anfang, entsprechende Datensätze löschen