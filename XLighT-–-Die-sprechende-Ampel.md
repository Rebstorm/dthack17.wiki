Wir entwickeln eine günstige Ampelnachrüstung für die SmartCity, das Autofahrer*innen* und Fußgänger*innen* auf ihrem Smartphone über eine einfache Push-Nachricht informiert, sobald ihre Ampel Grün wird. Somit wird das Problem aufgegriffen, dass sehr viele Verkehrsteilnehmer während der Wartezeit an der Ampel auf ihr Smartphone schauen, und hilft die sehbehinderte bei der Orientierung.  

# Übersicht

## Bestandteile der smarten Ampel Prototyp 
- Zentrale Stadtdatenbank
- iBeacon
- simulierte Ampel
- Empfängerapp 

### Die Stadtdatenbank 

- Backend mit Datenbank, dass die Zustände aller Ampel darstellt
- Datenbank Lokation:  [https://labs.basti.site/?beaconid=12312412412](https://labs.basti.site/?beaconid=12312412412)
- Hat ein Endpunkt die an die Empfängerapp für ID einen Ampelzustand liefert 
- In der Datenbank 
  - ID 
  - Lokation
  - Aktuelleer status
  - Entfernung Ampel 
 
### iBeacon   

- **RaspberryPi 3** als iBeacon
- iBeacon sendet Ampel ID aus
  - ID der Ampel, die zur ID in der Stadtdankenbank passt 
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
    - *Keine*, *Nur wenn Bildschirm ist aktiv*, *Immer* 
    - nur beim grünes Ampel oder beim grün/rot Ampel, oder nur rotes Ampel 
  - .. 
- Widget um Anwendungsmodus zu ändern 
![Empfängerapp-IMG2](https://github.com/Rebstorm/dthack17/blob/master/smartampel/graphics/XLight_FrontEnd_2.png)

### Mögliche Erweiterungen / Entwicklungen

- Fahrrad Modus
- Temperatur, Luft Qualität Messen
- Verkehr Messen
- Bi-Direktional Kommunikation
  - Priorisierung
  - Emergency Ampel Change (Polizei, Rettungswagen, etc.)
- Kommunikation mit Google Waze API - Verkehrsstatus Update
- Routenoptimierung durch Ampelinformation 

# Detaillierte Beschreibung

### Die Empfängerapp 

- Konfigurationsoberfläche
  - Anwendungsmodus: Fußgänger, PKW, Eigenes
    - Als profilen einstellbar
    - Indikative zeichen wenn aktiv: rot oder grün
  - Notificationsmodus: 
    - *Keine*, *Nur wenn Bildschirm ist aktiv*, *Immer* 
    - nur beim grünes Ampel oder beim grün/rot Ampel, oder nur rotes Ampel 