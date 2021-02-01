Homepage of our wiki for the LNDW demonstrator project

# Über unser Projekt


## given task
The aim of the project should be a demo in the context of "IoT Security", which can be presented at the LNDW (Lange Nacht der Wissentschaften). There are no limits to your creativity! One possibility would be, for example, a warning system for your own smart home: One (or more) IoT device (s) are put into operation taken and controlled via the smartphone. Then it is attacked, manipulated, and taken over by an attacker. The smartphone app or an LED traffic light report this to the legitimate user and offer to initiate a countermeasure. This then leads the system back into a "healthy", green state.

## Idea
We use an [old software project] (https://github.com/HendrikVE/smarthome2) from Hendrik to build a small smart home demonstrator that monitors windows or doors and informs the user about the status. We then demonstrate various attack scenarios and possible countermeasures.

## Planned demonstrations
* Suspend OTA update web server (with a loophole)
   * Web server is being used and a manipulated binary file is being uploaded
   * Secure Boot of the ESP32 detects this, aborts the update and sends a warning message to the app
* WLAN interference / Jamming
* Energy Depletion Attack
* unsecured MQTT
   * Include unknown esp32 in the network and send incorrect data about window status
# Software:
* Smartphone apps for visualization of an attack / control of the smart home components
* Connection via bluetooth and display of traffic light system

# used Harware
* 3x Raspberry Pi 3
* 3x Netzteil for Pi
* 3x micro-SD-Card(min 8 GB, Class 10)
* 1x housing for the Pi
* 1x 3er Pack ESP32
* 1x 3er Pack Micro-USB cable
* 1x 5er Pack magnetic switches
* 1x Jumper cable

# used Software
* Home Assistant oder openHAB as Smarthome-central control and as basis for the cell phone app
* apache or nginx
* MQTT
