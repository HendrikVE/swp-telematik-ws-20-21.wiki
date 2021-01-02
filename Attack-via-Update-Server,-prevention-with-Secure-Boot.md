In this attack a hypothetical security flaw in an Update-Server for the ESP32 is used to upload a malicious firmware image. Without secure boot, the ESP32 would write the malicious image into its flash memory, however with secure boot it won't because the image is not signed. This shows the additional layer of security that secure boot provides. 

# OTA Update

The Espressif IDF for the ESP32 provides Over the Air(OTA) Update functionality, in which the ESP32 receives a new firmware image and writes it into an empty partition. It then reboots from that partition. In our case, the openhabian Raspberry Pi also runs an nginx server which hosts the updated firmware image. The ESP should also check that the image on the server is actually new so that it doesnt update itself forever. 

First we need to install nginx on the pi.
`sudo apt install nginx`

Then get the config file for the nginx server located at
swp-telematik-ws-20-21/openHABian/res/nginx/conf.d/ota.conf 