# Set Up the Rasberry Pi

## Requirements

* 1 Rasberry Pi with 16GB SD card or more
* 1 USB-Stick 8GB or more
* 1 private & public  key pair for ssh kommunikation with the rasberry pi
* 1 private key file for encrypting the ESP-Rasberry communication

## Setting Up OpenHabian

### Installing Openhabian

go To [https://www.openhab.org/](https://www.openhab.org/) and Download OpenHabian 3. Install the Image on the SD-Card. you can use the programm Etcher for this. Now insert the SD Card into the pi and start the pi. Wait until the installation is finished. The standard username and password for the openhabian system is **openhabian:openhabian** . Clone the project Repository into your Home folder. Then shutdown the pi.

### Copying Setup Scripts

_All information for this part can also be found in the readme file in swp-telematik-ws-20-21/openHABian/scripts/local_machine/_

mount the SD card on a computer and open the partition rootfs. All following paths are related to rootfs partition on the SD card.
1. add your public key from the first keypair to /home/openhabian/.ssh/authorized_keys by opening the file and pasting the public key inside it.
2. open /etc/ssh/sshd_config and modify the following lines
   * change #PermitRootLogin prohibit-password to PermitRootLogin no
   * change #PasswordAuthentication yes to PasswordAuthentication no
   * change #PermitEmptyPasswords no to PermitEmptyPasswords no
        
save your changes and put the SD card back in to the Raspberry Pi to boot it. After it is Booted, navigate to ~/swp-telematik-ws-20-21/openHABian/scripts/local_machine/ and run remote_setup_pi_openhabian.sh to start the setup process for this project. Please follow all directives of the Script.

afterwards make sure to copy the generated certificates to a USB-Stick

### Configuring Putty to connect to the rasberry pi

TODO

# Set Up the ESP and ESP-Programming Environment

We use the ESP-IDF to build the firmware and flash it onto the ESP 32 chip.

put here which git to clone.

Add the following to your `.bashrc`:

```
export PATH="$HOME/esp/xtensa-esp32-elf/bin:$PATH"
export IDF_PATH=~/esp/esp-idf
export PATH="$IDF_PATH/tools:$PATH"
```
