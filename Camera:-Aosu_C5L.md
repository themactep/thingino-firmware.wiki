# Aosu C5L (also Dekco DC5L) (Preliminary 7/19/25)
<img height="480" alt="image" src="https://github.com/user-attachments/assets/ba6f11f8-4b2f-46f3-8f14-7c2e5de1bddd" />

2K Security Camera Outdoor/Home, 360°Pan-Tilt View 2.4G WiFi Security Camera, IP66 rating, 16MB flash-memory

Also seen listed as Aosu CL5 / Dekco DCL5; these appear to be rebranded versions of identical hardware.

### Disassembly
There are four Phillips screws recessed in the back, bottom of the camera bulb. Remove the four screws and the two halves of the bulb shell will come apart to reveal the PCB.

The serial (UART) pins are clearly marked, to the top-left side of the Ingenic chip.

### T23 Version
As of July 2025, Amazon is shipping the T23N version with the MOBCSI Q35343U100 WiFi module.  The firmware is currently under development.

T23 version WiFi Module:

<img height="480" alt="image" src="https://github.com/user-attachments/assets/e8c2fc91-ce44-4a02-92c4-cc786cc8d131" />

T23 version Main Board:

![Aosu_C5L_main_board](https://github.com/user-attachments/assets/130b2fef-23df-456b-a35d-8ca66a7f807c)


### T31 Version
The T31 version comprises T31L, SC3336, RTL8188FTV, 16MB.  Here is the [current T31L firmware](https://github.com/themactep/thingino-firmware/releases/latest/download/thingino-aosu_c5l_t31l_sc3336_rtl8188ftv.bin).  Currently, the installation of Thingino firmware requires camera disassembly along with putting the firmware on an SD card and using the flash glitch (shorting pin 5+6) method, or doing programming [inplace with a CH341A device.](https://github.com/themactep/thingino-firmware/wiki/Installation:-General#programming-with-ch341a-in-place).

#### T31 - V3 PCB
FOR THE V3 version of the T31 motherboard, the 8-pin chip to the right of the T31 (labelled "U15") **IS NOT** the memory chip (it's actually the audio amplifier ...the big hint being the speaker plug/socket right next to it), so **do not** short pins 5 & 6 of _this chip_ when trying to flash new firmware.

![Aosu-C5L-V3](https://github.com/user-attachments/assets/501ee61b-50f1-4216-8ee7-cc4b654f8700)

The actual memory chip (labelled "U7") is on the other side of the PCB next to the lens, meaning you have to unscrew the four corner, black-headed screws (but not the two in the middle which hold the lens assembly) and take the board out of the housing shell to be able to program it (to prevent damage, you should temporarily remove your SD-card before trying to wrangle the board out of the housing ...but don't forget to replace it before beginning the flash process).  This all means that the programming procedure becomes even more finicky, as you now need to hold the board still while holding your screwdriver across pins 5 & 6 of U7, while also toggling power.  Or train your pet octopus.

![Aosu-C5L-V3-lens-side](https://github.com/user-attachments/assets/1beebb8e-a967-4629-9b7b-cd0dc520150e)

Note that the labelling on the chip show it to be a 128Mb (16MB) 3v3 part.

![fr_1343](https://github.com/user-attachments/assets/0de447ad-275e-4780-8e86-b80e2dfd238d)


