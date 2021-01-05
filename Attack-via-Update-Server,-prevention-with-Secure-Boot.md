In this attack a hypothetical security flaw in an Update-Server for the ESP32 is used to upload a malicious firmware image. Without secure boot, the ESP32 would write the malicious image into its flash memory, however with secure boot it won't because the image is not signed. This shows the additional layer of security that secure boot provides. 

# OTA Update

The Espressif IDF for the ESP32 provides Over the Air(OTA) Update functionality, in which the ESP32 receives a new firmware image and writes it into an empty partition. It then reboots from that partition. In our case, the openhabian Raspberry Pi also runs an nginx server which hosts the updated firmware image. The ESP should also check that the image on the server is actually new so that it doesn't update itself forever, which it does at the moment.

First we need to install nginx on the pi.

`sudo apt install nginx`

Then get the config file for the nginx server located at `swp-telematik-ws-20-21/openHABian/res/nginx/conf.d/ota.conf` and copy it to the Pi at `etc/nginx/conf.d`. The config file enables ssl.

`server {
    listen          4443 ssl default_server;
    listen          [::]:4443 ssl default_server;
    server_name     SERVER_IP;
    root            /var/www/html/;

    ssl_certificate /home/openhabian/CA/SERVER_IP.crt;
    ssl_certificate_key /home/openhabian/CA/SERVER_IP.key;

    ssl_client_certificate /home/openhabian/CA/ca.crt;
    ssl_verify_client on;

    location / {
        try_files $uri $uri/ =404;
        auth_basic "Restricted Content";
        auth_basic_user_file /etc/nginx/.htpasswd;
    }
}`

You have to replace `SERVER_IP` at `server_name` with the IP of the Pi. The certs you can name whatever you want of course. For the certificates, we will reuse the certificates used to set up the mqtt connection. Meaning on you local machine in `swp-telematik-ws-20-21/ESP32/window_alert/src/storage/certs` there is already `client.crt`,`client.key` and `ca.crt`. The CA-Certificat should also be on the PI already. Copy it to `ssl_client_certificate`. All we need to do is create a new certificate for the nginx server and signing it with `ca.key`(which you hopefully have kept).

First we create the private key.

`openssl genrsa -out nginx.key 2048`

Then we create the certificate signing request. When it asks you for the Common Name, you must give the IP of the server.   
 
`openssl req -new -nodes -key nginx.key -out nginx.csr`

Finally, create the certificate and let the ca sign it. 

`openssl x509 -req -in nginx.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out nginx.crt -days 500 -sha256`

Copy `nginx.crt` to `ssl_certificate` and `nginx.key` to `ssl_certificate_key`. 

Thats it for the certs. 

Finally, install `htpasswd` with `sudo apt install apache2-utils`.
Use `htpasswd -c /etc/nginx/.htpasswd username` to create a username password file. 

Now, restart nginx. `sudo service nginx restart`. 

On your local machine, run `make menuconfig` in `swp-telematik-ws-20-21/ESP32/window_alert`. Go to the point `OTA config` and enter all the info. Note that the ESP will request the file relative to `root` in `ota.conf`.  You can now flash the ESP, and it will connect to the server for updates very securely with ssl and a password. The plan is hopefully that all of this setup stuff will be automated soon.

