### Ingenic Cloner Utility

The Ingenic Cloner application is a PC side utility that interfaces with the "USB-Boot" mode built into Ingenic SOCs.  By placing the SOC into "USB-Boot" mode, you are able to use the Ingenic Cloner application to directly flash the firmware chip without physically removing, or interfacing to the flash chip.

### Blank Flash or Missing Bootloader

If you are flashing a blank flash memory chip, or the bootloader is not installed, the Ingenic SOC will default to "USB-Boot" mode.  Shorting pins on the flash chip is **not** required in this case.

### Shorting pins on flash chip

The first thing to do is locate the flash memory chip on the camera circuit
board. Typically this is a square chip with 8 pins labeled 25Q64 or 25Q128,
rarely 25L64 or 25L128. If you have trouble locating the chip, try taking
some pictures of your board from both sides.

__Do not try to short-circuit any random chip! It will most likely burn your camera circuit.__

Once you are ready to begin, short-circuit pins 5 and 6 of the flash chip with a small metal object,
a screwdriver or tweezers.

Pins 5 and 6 of the SOIC8 chip are on the opposite corner of pin 1, indicated
by the embossed or drawn dot next to it.

![image](https://github.com/themactep/thingino-firmware/assets/12115272/99b712c9-a703-4ab9-a36f-155322faaebd)
![image](https://github.com/themactep/thingino-firmware/assets/12115272/7fe91e38-561f-484e-bca5-9d3b91932404)

![image](https://github.com/themactep/thingino-firmware/assets/12115272/e8696ffe-a754-4a6e-8a85-28e9fea079b1)

![image](https://github.com/themactep/thingino-firmware/assets/12115272/85955dd9-558c-4be9-81e7-6edae7cf4548)
![image](https://github.com/themactep/thingino-firmware/assets/12115272/ea6aa375-2449-4383-96dc-0fd401acbd9c)
![image](https://github.com/themactep/thingino-firmware/assets/12115272/a8357081-5808-4006-af2d-61dd9c5cfdff)
![image](https://github.com/themactep/thingino-firmware/assets/12115272/4a61ac5b-4096-4098-aa16-401dd9a211a5)
![image](https://github.com/themactep/thingino-firmware/assets/12115272/10ece6f1-5bec-479b-9570-814620756b10)
![image](https://github.com/themactep/thingino-firmware/assets/12115272/abf5981b-d43f-4ac7-b108-d1fddc6fa217)
![image](https://github.com/themactep/thingino-firmware/assets/12115272/4d365132-66f5-4d77-bb3b-c633d188695b)
![image](https://github.com/themactep/thingino-firmware/assets/12115272/e0228539-a843-4b6a-a928-4c7b16ce2e0f)
![image](https://github.com/themactep/thingino-firmware/assets/12115272/2acdcbfa-4224-41e3-afff-476784ca6cf6)
![image](https://github.com/themactep/thingino-firmware/assets/12115272/a8c4fb03-9f27-4cd3-b767-aed777b44029)


---

### Download Cloner Bundle
- [ingenic cloner bundle](https://github.com/gtxaspec/ingenic-cloner-profiles/releases/download/latest/cloner_profiles.ingenic)

---

### Ingenic Cloner Application Guide

1. **Accessing Cloner**: 
   - Navigate to the "cloner-2.5.xx-ubuntu_alpha" directory, with "xx" indicating your downloaded version of Cloner.

2. **Preparing Backup Directory**
   - create a folder named `0_Firmware_Root` inside the cloner directory.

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
   - It may take up to 30 seconds for Cloner to recognize the device. Check your "Device Manager", or `dmesg` for the Ingenic Cloner device.  

10. **Completion**: 
   - Once all progress bars turn green, the operations are complete.

---

Carefully follow these steps to ensure the Cloner application is set up correctly and operates as expected.