# Xiaomi Mijia 1080p Camera [SXJ02ZM]

This page outlines the necessary changes required to run the Thingino firmware on the Xiaomi Mijia 1080p camera, also known as the SXJ02ZM.

![image](https://github.com/user-attachments/assets/d1302d7a-3504-43b8-81c4-d744ed2815fd)

The camera specifications are as follows:

* Processor: Ingenic T20L  
* SPI Flash: Windbond W25Q128JVSO  
* Audio Amp: Chipstar CS8122S  
* Wifi Chip: Realtek RTL8189FTV  
* CMOS Image Sensor: PS5250  

Stock firmware [bootlog](https://github.com/gabest11/Xiaomi-Mijia-1080p-2018/blob/master/bootlog.md)

# Getting the Firmware
You have several options to obtain a compiled binary for this camera:

1) Precompiled [release](https://github.com/themactep/thingino-firmware/wiki/Releases) 
2) [Compile](https://github.com/themactep/thingino-firmware/wiki/Building-from-sources) your own firmware  

## Compiling the Firmware
It is recommended to use the LXC or Docker-based development environment prepared for compiling Thingino.  
Once the environment is set up, run `./user_menu.sh` and select the camera **xiaomi_sxj02zm**.  
After several minutes, the firmware will be compiled, and you will get a file named `thingino-xiaomi-sxj02zm.bin`.  

# Flashing the firmware
## 1. Needed material
1. CH341A Programmer
2. Programmer Testing Clip for SOP8 packages
3. Programmer Software like _CH341Av1.29_ or _Colibri_CH341_
4. Soldering iron
5. Solder Flux
6. Phillips Screwdrivers (size PH00, or PH0)
7. A piece of plastic foil (e.g. kapton tape) to isolate the vcc pin when programming the chip

![image](https://github.com/user-attachments/assets/9ad5c648-a18a-46b1-bf1f-b274fa42d835)

## 2. Case disassembly
- Remove the back of the camera, starting from the botton.

![image](https://github.com/user-attachments/assets/95778b87-3e59-4283-b2f0-a34832b8b0bb)

- After the back has been losen, carefully remove the speaker/mic connector before removing the back.

![image](https://github.com/user-attachments/assets/75c99728-bdc5-4314-9ce9-4f7b7d6b1295)

- Unscrew the 3 black screws to separate the board from the front cover. Leave the middle screws in there!

![image](https://github.com/user-attachments/assets/9ed31e2b-8140-4c35-bde9-003c99d20ecd)

## 2. Desoldering

- Desolder the VCC leg (Leg 8) of the SOP8 chip.

![image](https://github.com/user-attachments/assets/e13c6305-0a97-412c-bed0-1527905f5500)
![image](https://github.com/user-attachments/assets/e0c72d94-01f6-43ff-905e-9d6da9b97c73)

- Put a piece of plastic foil between the desoldered leg and the PCB. We do this to avoid powering-up the whole PCB through the chip+programmer, as the chip would net be flashable like this.

![image](https://github.com/user-attachments/assets/b5da51f6-31a1-45dc-83be-c906feb7e234)

## 3. Conecting the SPI Flash to the programmer
- Put the programmer clip tight on the SOP8 package, having in mind that the red cable is always for PIN1. Make sure it sits tight on the SOP8 package.

![image](https://github.com/user-attachments/assets/238a6fe9-7f0f-4873-802d-04ca7e9cf1db)

- Connect the clip cable to the programmer as seen in here.

![image](https://github.com/user-attachments/assets/994bef29-55ea-408a-9ce1-84f8e91631fb)

- Plug in the programer to the computer and start the flashing process.

## 4. Flashing
It is recommended to make a backup of your data before flashing a new firmware. So please, make a _read_ and save the bin file.

Then, you will be ready to flash a new firmware:
1. `Erase` the flash
2. `Read` to check if all values are 0xFF (Empty)
3. Open the `thingino-xiaomi-sxj02zm.bin` file and press `Write`
4. After flashing, it is recommended to make a `Verify`

## 4. Soldering and mounting the camera
After a succesfull flashing, you will have to solder the SOIC-8 leg again.
Then, assemble the camera again and turn on.

_Thanks to [amricko0b](https://github.com/anmaped/openfang/commits?author=amricko0b) who wrote the dissasembly instructions in openfang repo_

# Starting thingino
Thingino is ready to start. You will have to follow [these instructions](https://github.com/themactep/thingino-firmware/wiki/Configuration:-Wi%E2%80%90Fi-Access) to configure WiFi Access.

# Camera Debug
You can debug and access the Linux console of the camera in two ways:

1. Via SSH. It is recommended to use a public/private key pair as explained [here](https://github.com/themactep/thingino-firmware/wiki/SSH-Access-Keys), although it is not mandatory.
2. Via UART, directly on the camera.

### UART Access
Using a USB UART-TTL cable, you can directly access the camera's console by connecting to the pins on the mainboard.  
In order, the pins are labeled as Tx, RX, GND, GND, and N/A.

![image](https://github.com/user-attachments/assets/0d3eae67-05b8-4454-8f67-a8653954f0fb)

# Camera Update
These are recommendations based on experience.

## Partial Update
Before updating the camera, it is necessary to adjust the memory addressing and size values to ensure there is enough space for the update in the system. To do this, connect through SSH or UART and run the following command before updating:

`fw_setenv osmem 40M@0x0; fw_setenv ispmem 8M@0x2800000; fw_setenv rmem 16M@0x3000000; reboot
`

This will allocate more space to the system memory, reducing the memory available to other parts of the system.

After rebooting, update the camera following the instructions [here](https://github.com/themactep/thingino-firmware/wiki/Updating-Firmware). Once the update is complete, restore the memory values to their default settings with the following command:

`fw_setenv osmem 32M@0x0; fw_setenv ispmem 8M@0x2000000; fw_setenv rmem 24M@0x2800000; reboot
`

## Full Update
1) Download the correct bin file and rename to `autoupdate-full.bin`
2) Place it into a microSD with FAT32 format
3) Insert it into your camera and power on
4) Wait until upgrade is done. Your camera will be accesible through WiFi AP called _Thingino_.

