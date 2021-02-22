# How to setup and demonstrate this project

This project provides 3 different attacks (see [[Attacks]]). For demonstration you will need to the Raspberry Pi and flash 4 esp32 like the following:

- esp32-1 (with signature check) and ESP32-2 (without signature check) for the OTA update attack
- esp32-3 for the WLAN deauthentication attack
- another esp32 with a duplicated ID, e.g. esp32-1 for the spam attack

You will also need to connect a speaker (mandatory) and a monitor (optional, but then you will need ssh access) to the Raspberry Pi.

Our openHAB setup provides 2 sitemaps, one for the OTA attack and one for the WLAN deauthentication attack. For the third attack you can simply reuse the OTA sitemap.

The security system has 3 levels: 
- 0 -> idle
- 1 -> warning
- 2 -> alarm

When changing to alarm, an alarm sound will be played until the level is switched back to Idle. An alarm will be triggered while the Security System is active and an ESP sends a window status "OPEN" to openHAB. The system goes in to the warning level when the ESP32-1 publishes a value on topic `openhab/alarm/warning`. It will also publish a value on its error topic. The reason of the warning will then be displayed on the sitemap. The warning message will be cleared when changing the alarm level back to idle.