# Introduction

One Way to disable an iot device is by disconnecting it from the network. If it cant report a status change, like the opening of a window, our security system cant report the change to the system owner. There are two methods to achieve this, one is to complete block the wlan frequencies with a jammer. But this would lead to a widespread disruption in services and be easily detectable by all in the area. A better solution is to selectively block the single device which monitors the window. For that we can use a maintenance frame in the WLAN protocol. This function allows us to tell a device to disconnect from the network. Since the frame doesn't use any encryption, it can be easily faked. By repeatedly sending this frame we essentially execute a denial of service attack on the iot device and block it from reporting back.

# Prerequisites

1. Your Own test-network with our smart-home example project set up. Never attempt this on a network that you do not own.
2. The Mac address of your iot device and the BSSID (Mac address) of your router from your testnetwork
3. A notebook, preferable with a linux system and wlan capable to simulate the attacker and the linux paket aircrack-ng installed
	You can install it with
	`sudo apt-get install aircrack-ng`

# How to Attack

1. kill all other processes which currently use your wlan adapter.
	`airmon-ng check kill`

2. start the wlan deauthentication attack
	`aireplay-ng -0 0 -a [MAC-WLAN (BSSID)] -c [MAC iot-device] `

the iot device  is now blocked. You can stop the attack with strg-c

# How does the attacker do it in the real world?

...