The [[Installation: General]] page provides general information that's independent of SoC and vendor on how to install Thingino.

Certain cameras allow the installation by leveraging the vendor's firmware update process without requiring tools to open the device.
Be aware that this process may be changed by the vendor, so there's no guarantee that this method will continue to work.  
Nevertheless, we share instructions for certain devices.

## Cinnado D1 based on T23N or T31L SoC

- Last update: 3 November 2024

You can also follow along with this Youtube video! https://www.youtube.com/watch?v=40MUbIXVBNI


### Verifying the SoC Model of Cinnado D1

To verify which of the known SoCs was used in the Cinnado D1 the case needs to be opened. The case is divided into two parts and the upper case is clipped into the bottom. You don't need to unscrew your camera. Carefully remove the upper case perhaps with a small tool. After that you can adjust the camera to see the board and which chipset has been used. You can follow this Youtube video to see how to open the cam. https://www.youtube.com/watch?v=94NXZh3LTSo

<img src="https://github.com/user-attachments/assets/80766e30-c062-45f7-96e8-506066560639" alt="Cinnado D1" width="500">


### Update Process

The [Cinnado D1](https://www.cinnado.com/D1) and [AOQEE C1](https://www.aoqee.com/C11pack) stock bootloaders will look for a file `v4_all.bin` which if present, will be used to replace the device's firmware.

The steps would be as follows:

First, download the appropriate firmware image for the processor model you identified from https://thingino.com/

Now, rename the firmware file to v4_all.bin and place it on the SD card.

Eject the card, put it in the camera, turn it on and wait two minutes, then follow the [[Wifi Portal Setup Process|Configuration:-Wi‐Fi-Access#captive-portal]].

## WUUK Y0510 based on T31X SoC

You can follow along with this Youtube video! https://youtu.be/4-NrAt4KjkE
### Update Process
See more details here:  [[Camera:-Wuuk-Y0510]]

Backup of original firmware will be in backup directory. It can be restored by copying it at the root directory of sdcard.


## Wyze Cam Pan v3 via the stock OTA channel (T31X)

- Last update: 25 October 2026

The [wyze-v3-ota](https://github.com/joeblack2k/wyze-v3-ota) tool flashes Thingino through Wyze's own firmware-update process: DNS for the Wyze cloud endpoints is redirected to a host you control running the tool's MQTT-over-TLS broker and payload server, the stock updater is triggered remotely, makes a verified full flash backup, then flashes Thingino partition by partition. No disassembly is needed; the camera only needs to still run stock firmware on a network you control. The repository reports the flow verified end-to-end on two Pan v3 units.

Requirements and caveats: see the [Wyze/Hualai camera page](https://github.com/themactep/thingino-firmware/wiki/Camera:-Hualai-(Wyze,-Atom,-Neos,-Personal)). Note the Pan v3 requires Image Builder **master**-branch images.

**Not in a rush?** An SD-card installer for the Pan v3 (with automatic factory firmware backup) is coming soon from [WLTechBlog](https://github.com/wltechblog/thingino-installers) — simpler than the OTA route; prefer it if you can wait.

## Wansview W6 / T21
- Coming soon

## Information about other cameras that support a No Tool Install

Josh from [WLTechBlog](https://www.youtube.com/@wltechblog) published a number of videos describing the process for multiple cameras:

- [Wyze Cam V2](https://youtu.be/SyJ05t_pgEQ) Docs: https://github.com/wltechblog/thingino-installers/tree/main/wyze-cam-2
- [Wyze Cam V3](https://youtu.be/dcpuRz04zVg) Docs: https://github.com/wltechblog/thingino-installers/tree/main/wyze-cam-3
- [Cinnado D1](https://youtu.be/phqR49t75Ak) Docs: https://github.com/wltechblog/thingino-installers/blob/main/cinnado-d1/README.md
- [Wansview W7](https://www.youtube.com/watch?v=jCRiIljSWlw) Docs: https://github.com/wltechblog/thingino-installers/tree/main/wansview-w7