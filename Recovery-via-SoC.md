### Ingenic Cloner Utility

The ingenic cloner application is a PC side utility that interfaces with the "USB-Boot" mode built into Ingenic SOCs.  By placing the SOC into "USB-Boot" mode, you are able to use the ingenic cloner application to directly flash the firmware chip without physically removing, or interfacing to the flash chip.

### Blank Flash or Missing Bootloader

If you are flashing a blank flash memory chip, or the bootloader is not installed, the Ingenic SOC will default to "USB-Boot" mode.  Shorting pins on the flash chip is **not** required in this case.

### Shorting pins on flash chip

The first thing to do is locate the flash memory chip on the camera circuit
board. Typically this is a square chip with 8 pins labeled 25Q64 or 25Q128,
rarely 25L64 or 25L128. If you have trouble locating the chip, try taking
some pictures of your board from both sides.
.
__Do not try to short-circuit any random chip! It will most likely burn your camera circuit.__

Once you are ready to begin, short-circuit pins 5 and 6 of the flash chip with a small metal object,
a screwdriver or tweezers.

Pins 5 and 6 of the SOIC8 chip are on the opposite corner of pin 1, indicated
by the embossed or drawn dot next to it.

![image](https://github.com/themactep/thingino-firmware/assets/12115272/99b712c9-a703-4ab9-a36f-155322faaebd)
![image](https://github.com/themactep/thingino-firmware/assets/12115272/7fe91e38-561f-484e-bca5-9d3b91932404)

![image](https://github.com/themactep/thingino-firmware/assets/12115272/e8696ffe-a754-4a6e-8a85-28e9fea079b1)

![image](https://github.com/OpenIPC/wiki/assets/12115272/632e5cb9-0b5d-406b-a268-7c4b65781828)
![image](https://github.com/OpenIPC/wiki/assets/12115272/5b9fed70-031e-42ea-89b6-292cc2f34458)
![image](https://github.com/OpenIPC/wiki/assets/12115272/27f0d101-059d-41a1-a444-43bd137cf1b9)
![image](https://github.com/OpenIPC/wiki/assets/12115272/69c6f79d-1c88-45d9-b6a7-003345d72e56)

---

### Download Cloner Bundle
- [ingenic cloner bundle](https://github.com/gtxaspec/ingenic-cloner-profiles/releases/download/latest/cloner_profiles.ingenic)

---

### Ingenic Cloner Application Guide

1. **Connecting Device**:  Short the pins as described above, and plug the device into your computer, while holding the pins shorted. 
2. **Removing short**: Wait 5 seconds after plugging the device in, and release the short.
2. **Device Recognition**: Check your "Device Manager", or `dmesg` for the Ingenic Cloner device.  Once the device is seen, you may proceed to launch the cloner application.

1. **Accessing Cloner**: 
   - Navigate to the "cloner-2.5.xx-ubuntu_alpha" directory, with "xx" indicating your downloaded version of Cloner.

2. **Launching Cloner**: 
   - Open the `cloner` application. Ensure you are using version 2.5.43 or later for compatibility.

3. **Initial Setup**: 
   - Click "Load Image" and select the "cloner_profiles.ingenic" file.
   - If the lock level is "2", change it to "0". Enter '!@#' (exclamation, at symbol, number sign, without any quotation marks) as the password. The 'Config' button should reappear.

5. **Configuration Settings**: 
   - Click the 'Config' button in the top-right corner.

6. **Navigating Configuration**: 
   - In the Config window, under the "Info" tab, access various configuration menus.

7. **Device Specific Settings**: 
   - Select 'Platform T'.
   - Choose the appropriate SOC version for your device next to Platform 'T'.
   - Under 'Board', select the relevant operation:
     - `txxx_sfc_nor_reader_8MB.cfg` for 8MB flash chip devices.
     - `txxx_sfc_nor_reader_16MB.cfg` for 16MB flash chip devices.
     - `txxx_sfc_nor_writer.cfg` for writing individual partitions.
     - `txxx_sfc_nor_writer_full.cfg` to flash the entire chip.
   - Click "Save" to return to the main screen.

8. **Starting the Program**: 
   - With your desired profile loaded, click "Start" on the main screen.

9. **Device Recognition Procedure**:
   - Plug the USB cable into the device, leaving the other end unplugged.
   - Short pins 5-6 ON THE FLASH CHIP, not SoC or any other chip, use the photos as a reference, as described earlier in this document.
   - While maintaining the short, connect the USB cable to the computer. Wait 2 seconds, then release the short.
   - It may take up to 30 seconds for Cloner to recognize the device. Progress bars on the main screen will indicate ongoing operations.

10. **Completion**: 
   - Once all progress bars turn green, the operations are complete.

---

Carefully follow these steps to ensure the Cloner application is set up correctly and operates as expected.