Wir entwickeln ein Ampelsystem, das Autofahrer*innen und Fußgänger*innen auf ihrem Smartphone informiert, wenn ihre Ampel Grün wird.

# Bestandteile 

## Prototyp der smarten Ampel

- RaspberryPi 3 als iBeacon
- iBeacon sendet Ampelsignal aus (Fussgängerampel)
  - ID der Ampel, die zur ID in der STadtdankenbank passt 
- Orientierung und Co. wird vom native vom iBeacon gelöst 
- Richtantenne, um die genaue Richtung der Ampel zu beeinflussen 

## Die Stadtdatenbank 

- Backend mit Datenbank, dass die Zustände aller Ampel darstellt 
- Hat ein Endpunkt die mir für ID einen Ampelzustand liefert 
- dreamofjapan.de
- in der ID zurückgeleifert werden sollte der Straßenname 
- In der Datenbank 
  - ID 
  - Straßenname
  - AKtuelleer status
  - Entfernung Ampel 
  - GPS Koordinate der Ampel
  - GPS Koordinate des Beacon 

## Die Empfängerapp 

- NAtive Android-App
- Background-Prozess ohen eigene Oberfläche 
- Konfigurationsoberfläche
  - Darstellugn der Notifacations 
  - Nur Fußgängerampel  / Alle Ampelarten 
  - ..  
- Push Notifactions 
  - 
