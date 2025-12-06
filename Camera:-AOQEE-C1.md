AOQEE C1
--------

https://aoqee.com/C11pack

**Note: As of late September 2025, Amazon US began shipping the AOQEE C1 with a new WiFi chip variant labeled ATBM6062CU.**
You should be able to distinguish the newest version externally, since it has removable plastic stand, as opposed to the older, non-CU version, that used to have a fixed stand. ###EDIT### - Not True - Removable stand can be either CU or non-CU, fixed stand I have only seen non-CU, but who knows? Better check it, it's one screw.


Try the ATBM6062CU installer first if you purchased your camera after that date. If you chose the wrong firmware, Thingino will install but you will not see the provisioning AP. If this is the case, download the other firmware image from thingino.com and copy it to a FAT32 formatted SD card with the name `autoupdate-full.bin`. Insert the card in the camera and power it up. After a few minutes, power cycle the camera after removing the SD card.

**Do not use the installer method a second time. Use the `autoupdate-full.bin` method instead if a non-working version of Thingino has been installed. The installer method is intended only for first-time factory firmware replacement.**

You could also open the camera to physically identify the WiFi chip.

### Hardware

- SoC: Ingenic T23N (64MB)
- Image Sensor: SmartSense SC2336 (2MP)
- WiFi Module: ATBM6062 (USB), later versions: ATBM6062CU
- Flash Chip: NOR 8MB
- Power: 5V DC USB-A hardwired

### Installation

> [!WARNING]
> Cloner is not supported!


#### Programming from an SD card with a magic filename

![image](https://github.com/user-attachments/assets/b38cf862-43da-43f5-b5bc-db5aef27df93)

The Aoqee C1 can be flashed without disassembly by using an SD card only. For more detailed information, please check [No Tool Installation](https://github.com/themactep/thingino-firmware/wiki/Installation:-No-Tool-Methods). For other cameras, check the list at [Thingino Installers](https://github.com/wltechblog/thingino-installers).

1. Download the [zip image for the Aoqee C1 from the repo](https://github.com/wltechblog/thingino-installers/tree/main/aoqee-c1) above.
2. Use [Rufus](https://rufus.ie/en/) to take the zip file and put it on your SD card (FAT32 format recommended). Don't unzip it first.  Don't use a huge SD card. [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or [balenaEtcher](https://etcher.balena.io/) are probably OK also to put the image on the SD card.
3. Open the newly written SD card, rename autoupdate-full.bin to v4_all.bin if necessary.
4. With the camera powered off, insert the SD card into the camera.
5. Power up the camera.
6. Wait a couple of minutes. If the Thingino AP doesn't appear on its own, do Step 7 otherwise Step 8.
7. Power the camera off, pull the SD card, then re-power the camera.
8. You should see the Thingino AP available and ready to accept your credentials.  Remove the card as it is no longer needed.

On first boot of the camera into the Thingino UI, you may receive a "$TZ variable in system environment" message. This can be resolved by saving your timezone settings and then re-booting the camera from the UI again.

The Aoqee C1 can also be unbricked by using an SD card with the magic filename (autoupdate-full.bin), but it will need to be opened up to allow shorting pin 5 and 6 of the flash IC to trick the bootloader.  See more details on the Discord server, or within the Wiki.  Timing is critical and it may take a few times to figure it out.  Be patient, it will work.

Requirements:
- SD card


#### Programmer method

1. Open the rubber cover at the side of the camera and undo the screw.
2. Squash the camera body from sides and insert a guitar picker at the bottom
   part of the front cover, gentry pry the picker to remove the cover.
3. Undo the screws holding the PCB to get access to the flash chip on the back
   side of the PCB.
4. Clip the flash chip and use a CH341A programmer to install the firmware.

#### UART + SD card method

1. Download a firmware image from the [Thingino website](https://thingino.com/).
2. Copy the image to a FAT32 formatted SD card.
3. Connect the UART contacts to a USB to TTL adapter.
4. Power the device and interrupt the boot process to get to the U-Boot prompt.
5. Run the following commands line by line to flash the firmware.
   ```
   setenv baseaddr 0x82000000;
   setenv partsize 0x800000;
   mw.b ${baseaddr} 0xff ${partsize};
   fatload mmc 0:1 ${baseaddr} thingino-aoqee_c1.bin;
   sf probe 0;
   sf erase 0x0 ${partsize};
   sf write ${baseaddr} 0x0 ${filesize};
   reset
   ```

### UART

![aoqee-c1-uart](https://github.com/user-attachments/assets/c8c9ad71-8a95-4982-befb-d11108e7af31)

