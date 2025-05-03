AOQEE C1
--------

https://aoqee.com/C11pack

### Hardware

- SoC: Ingenic T23N (64MB)
- Image Sensor: SmartSense SC2336 (2MP)
- WiFi Module: ATBM6062 (USB)
- Flash Chip: NOR 8MB
- Power: 5V DC USB-A hardwired

### Installation

> [!WARNING]
> Cloner is not supported!


#### Programming from an SD card with a magic filename

![image](https://github.com/user-attachments/assets/b38cf862-43da-43f5-b5bc-db5aef27df93)

The Aoqee C1 can be flashed without disassembly by using an SD card only. For more detailed information, please check [No Tool Installation](https://github.com/themactep/thingino-firmware/wiki/Installation:-No-Tool-Installation). For other cameras, check the list at [Thingino Installers](https://github.com/wltechblog/thingino-installers).

The Aoqee C1 can also be unbricked by using an SD card with a magic filename, but it will need to be opened up to allow shorting pin 5 and 6 of the flash IC to trick the bootloader.  See more details on the Discord server, or within the Wiki.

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

