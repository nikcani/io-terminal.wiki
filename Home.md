# Architektur
- Zentrale Datenbank (https://snipeitapp.com)
- Scanner
  - QR-Code, Barcode, usw. Scan
  - Auswahl: Einbuchung oder Ausbuchung
  - Benutzererkennung (z.B. NFC)
- Übersicht über das Inventar mittels Webanwendung
- Ausbau: Lampe zeigt Location bei Abholung/Rückgabe an
- evtl. Handyapp, die die Funktion des Scanners ersetzt

## Skizze
```mermaid
graph TD

USER(fa:fa-user User)

BROWSER[fa:fa-desktop Device with Webbrowser]

SNIPEIT[fa:fa-database SNIPE-IT]

PI[[fa:fa-microchip PI]]
CAMERA[fa:fa-barcode PI Camera]
NFCSCANNER[fa:fa-wifi NFC Scanner]

ESP[[fa:fa-microchip ESP]]
LED[fa:fa-lightbulb LEDs]
BUTTONS[fa:fa-toggle-on Buttons]
DISPLAY[fa:fa-tv Display]
LOCK[fa:fa-lock Lock]

USER-->|interacts with|BROWSER
USER-->|sees|DISPLAY
USER-->|authorizes at|NFCSCANNER
USER-->|presses|BUTTONS
USER-->|uses|CAMERA

DISPLAY-->|presents|USER
LED-->|indicate|USER

BROWSER-->|HTTP Request|SNIPEIT
SNIPEIT-->|HTTP Response|BROWSER

PI-->|HTTP Request|SNIPEIT
SNIPEIT-->|HTTP Response|PI

NFCSCANNER-->|send code|PI
PI-->|request code|NFCSCANNER

CAMERA-->|stream|PI
PI-->|activate|CAMERA

ESP-->|serial bus|PI
PI-->|serial bus|ESP

ESP-->|controls|LED
ESP-->|controls|DISPLAY
ESP-->|controls|LOCK

BUTTONS-->|interrupt|ESP
```

# Ideas 
- Packstation- erweiterung- analogie
- Studentische Ausleihe (selfservice) Moxd Labor
- Nicht vertrauenswürdiger Umgebung
- Schließmechanismus - Lichtschranke 
- Neopixel library _nur_ für PlatformIO? Auch für MicroPython Esproino
- Warum Resperry PI? Warum ESP?

# Problems

- Zu wenig Stromstärke über USB 2.0 vom PI: https://www.elektronik-kompendium.de/sites/com/2212141.htm