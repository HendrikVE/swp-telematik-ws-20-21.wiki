You need to be familiar with the usage of the editor nano. If you arent, replace nano in the commands with your preferred editor.

## Setup

Run the command `sudo apt install dnsmasq hostapd` to install the needed packages. Edit dhcp config with `sudo nano /etc/dhcpcd.conf` and insert

```
interface wlan0
static ip_address=192.168.1.1/24
```

restart dhcp daemon with `sudo systemctl restart dhcpcd`, now check that ethernet interface (eth0) and wlan interface (wlan0) is available with `ip l`
