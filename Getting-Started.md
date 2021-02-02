Get this repo with: `git clone --recurse-submodules https://github.com/HendrikVE/swp-telematik-ws-20-21`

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

## Setting up the enviroment

We use the [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/) to build the firmware and flash it onto the ESP 32 chip. We use an older version for compatibility reasons.

Get it like this:
```
mkdir ~/esp
cd ~/esp
git clone --recursive https://github.com/espressif/esp-idf
cd esp-idf
git checkout d3e562907f18d0c01bcbed8e2b47a6cf5357c7df
```
If you put it in a different location you have to change all the paths accordingly (Don't do it). 

We also need to get the [compiler](https://docs.espressif.com/projects/esp-idf/en/release-v3.0/get-started/linux-setup.html):
```
cd ~/esp
curl --output xtensa-esp32-elf.tar.gz https://dl.espressif.com/dl/xtensa-esp32-elf-linux64-1.22.0-80-g6c4433a-5.2.0.tar.gz
tar -xzf ./xtensa-esp32-elf.tar.gz
rm ./xtensa-esp32-elf.tar.gz
```
Change the linux64 to linux32 in the url if you have a 32 Bit system. 

Now you can update the environment variables. 
Add the following to your `.bashrc` and then restart the bash:
```
export PATH="$HOME/esp/xtensa-esp32-elf/bin:$PATH"
export IDF_PATH=~/esp/esp-idf
export PATH="$IDF_PATH/tools:$PATH"
```

## Dependencies

This was the most problematic part for me, mostly because python2 is needed for the old version of the esp-idf. 
`sudo apt install git curl wget make libncurses-dev flex bison gperf python python-serial`


## Configuring and flashing the ESP

Now we can connect to the esp. The connection is established over serial port. First things first, you should add your user to
the `dialout` group, so that you have required rights to write to serial. Do this with `sudo usermod -a -G dialout $USER`. Adding a user to a group is not really registered until you re log-in, I don't really get it and would just recommend to restart your computer after you ran the command. It will safe you headaches. After you have restarted the computer, you can check your group membership with `id`.

Afterwards, list serial ports with `ls /dev/tty*`. Then connect the ESP to the computer with usb, and list the serial ports again. 
The port that has newly appeared is the one you use to connect. It will usually be `ttyUSB0`.
Navigate to `swp-telematik-ws-20-21/ESP32/window_alert` and run `make menuconfig`. 
This is a safe way to edit a file called `sdkconfig` which stores the configuration for the ESP. 
Navigate to `Serial flasher config` and set the `Default serial port` to `/dev/<serial-port>`, with `<serial-port>` being 
whatever you found before. 

Now you can run `make flash monitor`. `make` just (re)-builds the binary if necessary, `flash` flashes it and with `monitor` you can view what goes on on the ESP. So later you can just run `make monitor` to look onto the ESP. To break out of monitor mode, press `Strg+5`. Building the binary takes some time, you can add `-j 4` to use multiple threads for speed-up, however if building fails it won't be clear, so I would let it run through a first to see if they are errors.      
 
Hopefully it compiles. If it has flashed, the actual program starts. It will probably fail to connect to wifi because there are some other things you have to set in `make menuconfig`. 

