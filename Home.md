Startseite unseres Wikis zum LNDW - Demonstrator Projekt

# Über unser Projekt


## gestellte Aufgabe
Ziel des Projekts sollte eine Demo im Kontext „IoT Security“ sein, die z.B. auf der LNDW präsentiert werden kann. Ihrer Kreativität sind hierbei keine Grenzen gesetzt! Eine Möglichkeit wäre z.B. ein Warnsystem für das eigene Smart Home: Ein (oder mehrere) IoT Device(s) werden in Betrieb
genommen und über das Smartphone gesteuert. Dann wird es durch einen Angreifer attackiert, manipuliert, übernommen. Die Smartphone-App oder eine LED-Ampel melden das dem legitimen Benutzer und bieten ihm an, eine Gegenmaßnahme anzustoßen. Diese führt dann das System wieder in einen „gesunden“, grünen Zustand.
## Idee

Wir benutzen ein [altes Softwareprojekt](https://github.com/HendrikVE/smarthome2) von Hendrik um damit einen kleinen Smarthome demonstrator zu bauen, der Fenster oder Türen überwacht und den Nutzer über den Zustandt informiert. Anschließend demonstrieren wir verschiedene Angriffsszenarien und mögliche gegenmaßnahmen.

## Geplante Demonstrationen
* OTA Update Webserver aussetzen (mit einer Lücke)
* Webserver wird ausgenutzt und manipulierte Binärdatei wird hochgeladen
* * Secure Boot des ESP32 bemerkt dies, bricht das Update ab und gibt eine Warnmeldung an die App
* Funkstörung
* Energie Depletion Attack
* ungesichertes MQTT
* unbekannten esp32 ins Netzwerk einbinden und falsche Daten über Fensterstatus senden
# Software:
* Smartphone Apps für Visualisierung eines Angriffes / Steuerung der Smarthome Komponenten
* Verbindung über Bluetooth und Anzeige von Ampelsystem

[Meilensteine]

# verwendete Harware
* 3x Raspberry Pi 3
* 3x Netzteil für den Pi
* 3x micro-SD-Karte (mindestens 8 GB, Class 10)
* 1x Gehäuse für den Pi
* 1x 3er Pack ESP32
* 1x 3er Pack Micro-USB Kabel
* 1x 5er Pack Magnetschalter
* 1x Jumper-Kabel

# verwendete Software
* Home Assistant oder openHAB als Smarthome-Zentrale
* apache oder nginx
* Android / Swift für die App
* MQTT
