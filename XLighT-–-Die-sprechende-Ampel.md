Wir entwickeln eine günstige Ampelnachrüstung für die SmartCity, das Autofahrer*innen* und Fußgänger*innen* auf ihrem Smartphone über eine einfache Push-Nachricht informiert, sobald ihre Ampel Grün wird. Somit wird das Problem aufgegriffen, dass sehr viele Verkehrsteilnehmer während der Wartezeit an der Ampel auf ihr Smartphone schauen, und hilft die sehbehinderte bei der Orientierung.  

# Übersicht

## Bestandteile der smarten Ampel Prototyp 
- Zentrale Stadtdatenbank
- iBeacon
- simulierte Ampel
- Empfängerapp 

### Die Stadtdatenbank 

- Backend mit Datenbank, die die Zustände aller Ampel darstellt
- Datenbank Lokation:  [https://labs.basti.site/?beaconid=12312412412](https://labs.basti.site/?beaconid=12312412412)
- Hat ein Endpunkt die an die Empfängerapp für ID einen Ampelzustand liefert 
 
### iBeacon   

- **RaspberryPi 3** als iBeacon
- iBeacon sendet Ampel ID aus
  - ID der Ampel, die zur ID in der Stadtdatenbank passt 
- Orientierung und Co. wird native vom iBeacon gelöst 
- Richtantenne, um die genaue Richtung der Ampel zu beeinflussen 

### Ampel Simulation

- Ampel wird durch **ESP 8266** *(Node NCU)* simuliert
- Zentrale Datenbank sendet Ampel Status an Node NCU

### Die Empfängerapp 

- Native **Android**-App
- Background-Prozess ohne eigene Oberfläche 
- Konfigurationsoberfläche
  - Anwendungsmodus: Fußgänger, PKW, Eigenes
  - Notificationsmodus: 
  - Vibration einstellen
  - Ton einstellen
  - Service Status: ist es verfügbar? Wenn ja, Lokationstatus darstellen 
- Widget: um Anwendungsmodus zu ändern 

- Benutzeroberfläche:

![Empfängerapp-IMG2](https://github.com/Rebstorm/dthack17/blob/master/smartampel/graphics/XLight_FrontEnd_2.png)

### Mögliche Erweiterungen / Entwicklungen

- Fahrrad Modus
- Temperatur, Luft Qualität Messen
- Verkehr Messen
- Bi-Direktional Kommunikation
  - Priorisierung
  - Emergency Ampel Change (Polizei, Rettungswagen, etc.)
  - Datenbank für Beacons
    - Beacon ID
    - Beacon status (health check)
    - Ampel ID
- Kommunikation mit Google Waze API - Verkehrsstatus Update
- Routenoptimierung durch Ampelinformation
- Informationen an Selbstfahrende Automobile
- Mehrere Datenbanken:
    - APP sendet Lokationsinfo an Backend Server
    - Backend Server delegiert Lokationsspezifische Datenbank zu User Session zu
    - Lokationsinfo wird am Konfigurationsoberfläche dargestellt  
 

# Detaillierte Beschreibung

### Die Stadtdatenbank

- Endpoint: https://labs.basti.site/?beaconid=12312412412
- Current demo data: https://github.com/Rebstorm/dthack17/blob/master/smartampel/city-backend/xlight/demodata.csv
- Lauft an SQL Lite
- States:

       0 = Traffic light off
       1 = Traffic light green
       2 = Traffic light red
       3 = Traffic light yellow
       4 = Traffic light warnblink

- In der Datenbank sind:
  - Ampel ID 
  - Lokation
  - Aktueller status der Ampel
  - Entfernung Ampel und Beacon (für Zukunft entwicklungen.

### Die Empfängerapp 

- Konfigurationsoberfläche
  - Anwendungsmodus: Fußgänger, PKW, Eigenes
    - Modus funktioniert als Profile: erinnert den Konfiguration
    - Indikative zeichen wenn Modus aktiv: Ampel rot oder grün
  - Notifikationsmodus: 
    - *Keine*, *Nur wenn Bildschirm ist aktiv*, *Immer* 
    - nur beim grünes Ampel, oder nur beim rotes Ampel, oder sowohl beim grünes als auch beim rotes Ampel
  - Vibration: Ein / Aus
  - Ton: Ein / Aus
  - Service Status: ob es mit Zentral Server verbunden ist