# IoT Expertenthemen

## Node-RED
- https://wiki.moxd.io/display/IOT2022/Node+Red
- ease of use
- läuft auch auf schwacher Hardware
- community nodes
    - custom nodes möglich
- speichert nur in JSON

## Micropython
- https://wiki.moxd.io/display/IOT2022/MicroPython
- python interpreter for microcontroller
    - Einschränkungen
        - nur subset der standard lib
        - daher: nicht jede externe python lib tut einfach, nur mit glück oder spezielle libs tun
- python 3

## Rhasspy Voice Assistant
- https://wiki.moxd.io/display/IOT2022/Rhasspy+Voice+Assistant
- Wofür
    - Smarthome
    - Make un-smart devices usable via language
        - accessibility!
- Vorteile
    - Offline (Datenschutz & Dependencies)
- Nachteile
    - Höhere Kosten (Einrichtung und Betrieb)
- Mindestens: R-PI 4B

## CoAP
- https://wiki.moxd.io/display/IOT2022/CoAP
- IoT Network Com Protocol
- light weight
- 1 to 1 (vgl. http, aber weniger Ressourcen)
- Client Server
- Request Response Cycle
- RESTful-ish
- UDP (nicht so zuverlässig HIER IST DER TRADEOFF)
- uses an URI like HTTP
- DDOS anfällig
- DTLS wie TLS

## ZigBee
- https://wiki.moxd.io/display/IOT2022/ZigBee

## Beacons und Bluetooth LE
- https://wiki.moxd.io/display/IOT2022/Beacons+und+Bluetooth+LE
- B LE = Bluetooth mit geringem Stromverbrauch
- Beacons
    - Indoor Navigation
    - Advertising
    - Industrie 4.0
    - Diebstahlschutz
    - Zutrittskontrolle
    - CWA
- Läuft auf quasi allen Smartphones

## RFID & NFC
- https://wiki.moxd.io/pages/viewpage.action?pageId=114298723
- Initiator
- Target (Passive Mode)
- Suchen, Identifizieren, Verfolgen und Kommunizieren

## LoRa & LoRaWAN
- https://wiki.moxd.io/pages/viewpage.action?pageId=114298675
- LoRa Funktechnik
    - Stromsparend
    - weitreichend
    - Netzwerk für Geräte die Internet nicht schaffen
- LoRaWAN Netzwerkarchitektur
    - Hohe Netzwerkreichweite (10--65km)
    - Geringer Stromverbauch
    - Generell geringe Kosten
    - Relativ sicher
    - Kleine Übertragungsrate (TRADEOFF)
    - (noch) kein globales Netzwerk
    - recht wenige (256) Geräte pro Gateway

## Thread
- https://wiki.moxd.io/display/IOT2022/Matter+and+Thread
- Netzwerkprotokoll
- funktioniert ohne Hub/Gateway
- Mesh
- 2,4GhZ
- 250 Geräte
- stromsparend
- open source (anders als zigbee)

## Matter
- https://wiki.moxd.io/display/IOT2022/Matter+and+Thread
- ersetzt/ergänzt höhere ZigBee/homekit/... Schichten (Anwendungsschicht)
- setzt je nach Gerät und Use Case auf Thread, WiFi, Ethernet oder Bluetooth LE
- offener und einheitlicher IoT Standard

## 5G
- https://wiki.moxd.io/display/IOT2022/5G
- IoT Bedarf: mehr Geräte pro Zelle
- außerdem: mehr Bandbreite und geringere Latenz
- geringere Reichweite, aktuell schlechte Abdeckung
- Nachteile: Sicherheitsprobleme durch Komplexität, höherer Energiebedarf

## Mongoose
- https://wiki.moxd.io/display/IOT2022/Mongoose+OS
- zu viel Overhead
- gut für Prototypes

## Espruino
- https://wiki.moxd.io/display/IOT2022/Espruino
- JavaScript subset auf Microcontroller
- event based programming erlaubt stromsparenden Einsatz

## MQTT
- https://wiki.moxd.io/display/IOT2022/MQTT
