$15 NVR
=======

Hardware
--------

- SoC: Ingenic A1
- Connection: Ethernet RJ45
- Output: HDMI and VGA
- 2 USB ports
- 3.5mm audio jack
- Power: 12V barel jack, center positive

![image](https://github.com/user-attachments/assets/ae686f6a-fefd-4e1c-960e-5f8a776327c4)
![image](https://github.com/user-attachments/assets/9ed067cb-ec63-4b49-9065-e61fbc1e8d48)

### Installation
A fairly straightforward way to flash thingino/lightnvr is to use the builtin tftpdownload feature of the bootloader.

The first step is to prepare the tftp server on another machine, download the thingino image (thingino-smart_nvr_a1n_eth.bin) from the GitHub repository https://github.com/themactep/thingino-firmware/releases and place it in the tftp server directory (for example /private/tftpboot on a Mac).
You can rename it to something shorter for convenience, for example autoupdate-full.bin.


Once the tftp server is ready the next step is to establish a serial connection through the J3 header located between the DC power jack and the SATA power connector.
The pinout starting from left (SATA power) to right (DC power in) is VCC (3.3V), TX, RX, GND. The VCC connection can be omitted and the serial adapter must be 3.3V.
The parameters for the serial connection are 115200 8N1.

Once the connection is established power the board and using CTRL-C interrupt the bootloader which will drop you to a isvp_a1# prompt.
To prepare the bootloader to receive the image and then download it from your server these are the commands, mind that serverip and the other network parameters have to match your tftp server prepared earlier and network.

If you want to preserve the stock firmware you have to make a backup before this procedure.

```
watchdog 0;
setenv ipaddr 192.168.1.10
setenv netmask 255.255.255.0
setenv gatewayip 192.168.1.1
setenv serverip 192.168.1.254
tftpdownload autoupdate-full.bin
reset
```

The last command will automatically download the image from your tftp server and then proceed to first erase the flash and then write the new firmware.
With the reset command the board will reboot now with thingino.

### LightNVR required configuration

By default lightnvr tries to use /var/lib/lightnvr/ for recordings and other things which won't work on such small flash chip so you must configure it to use another storage, for example a SATA ssd.
Format the SSD using FAT32 and connect it to the board, it should be automatically recognized and mounted to /mnd/sda1.
Then edit /etc/lightnvr/lightnvr.ini as such:

Under [storage] change:

path = /var/lib/lightnvr/recordings to path = /mnt/sda1/lightnvr/recordings

mp4_path = /var/lib/lightnvr/recordings/mp4 to mp4_path = /mnt/sda1/lightnvr/recordings/mp4

Under [database] change:

path = /var/lib/lightnvr/lightnvr.db to path = /mnt/sda1/lightnvr/lightnvr.db

Under [models] change:

path = /var/lib/lightnvr/models to path = /mnt/sda1/lightnvr/models

Under [memory] change:

swap_file = /var/lib/lightnvr/swap to swap_file = /mnt/sda1/lightnvr/swap

Reboot the NVR and after a bit the thingino web ui should be available at the board ip while lightnvr will be at the same ip but port 8080.

Swapping ports
-----
If you think for an NVR board the main webui should be lightnvr you can easily swap ports between thigino web ui and lightnvr.

To put thingino on port 8080 edit /etc/init.d/S50httpd and change:

```
if [ -f "$PORTAL_MODE_FLAG" ]; then
	DAEMON_ARGS="-f -c $PORTAL_CONF"
else
	DAEMON_ARGS="-f -c $HTTPD_CONF -r Authentication"
fi
```

to

```
if [ -f "$PORTAL_MODE_FLAG" ]; then
	DAEMON_ARGS="-p 8080 -f -c $PORTAL_CONF"
else
	DAEMON_ARGS="-p 8080 -f -c $HTTPD_CONF -r Authentication"
fi
```
Note how we have now told the http daemon to use port (-p) 8080.

To put lightnvr on port 80 edit /etc//etc/lightnvr/lightnvr.ini and under [web] change port = 8080 to port = 80.

Reboot and now the two webui should've swapped places.



Usage
-----

Pair the NVR with a 2.5" SSD, add a 12V 2A power source, a mouse, and you have a fully working 
unit capable of handling up to 16 IP cameras.

![image](https://github.com/user-attachments/assets/92b1bf68-3fcc-4678-8e51-af83c3a4bbff)

## Connecting Camera over ONVIF

![image](https://github.com/user-attachments/assets/93b9aa05-5e84-4de5-af28-f5ca5c9926fa)

**Settings**

- Protocol: _ONVIF_
- Onvif version: _auto_
- Address: _<camera IP address>_
- Port: _80_
- Device information: _<empty>_
- Network type: _UDP_ or _TCP_
- User name: _thingino_
- Password: _thingino_ (or what you have changed it to)

## Playback

$15 NVR can play up to four channels simultaneously on the same screen.

![image](https://github.com/user-attachments/assets/bd0cdbf5-f55f-4f53-8a95-777495b9a7c5)

Where to buy
------------

#### Retail NVR

[![image](https://github.com/user-attachments/assets/ad99e40a-2ef4-491a-82f5-7d847404e637)](https://www.aliexpress.com/item/1005006224516280.html)

https://www.aliexpress.com/item/1005006224516280.html


#### Bare module

[![image](https://github.com/user-attachments/assets/e5e3da82-a172-4865-99d9-7905a107765c)](https://www.aliexpress.com/item/1005005445051845.html)

- https://www.aliexpress.com/item/1005005444782049.html
- https://www.aliexpress.com/item/1005005445051845.html

Resources
---------

[Firmware analysis](https://github.com/poptix/seeeasynvr)

[User Manual](https://pro5356451b-pic11.ysjianzhan.cn/upload/IVR6_0UserManuel20240228.pdf)

### 3D-Printed Shell

<img width="600" alt="image" src="https://github.com/user-attachments/assets/e5a9d5ad-a0fb-4c1c-910f-d5cc1c1a9c60" />

newer board/port layout: <https://www.printables.com/model/1148794-ingenic-a1-nvr-case-new-board-layout>



<img width="600" alt="image" src="https://github.com/user-attachments/assets/bf639f4b-febf-4d0a-b042-c191c088aaa0" />

legacy board/port layout: <https://www.printables.com/model/1094266-ingenic-a1-nvr-case>

