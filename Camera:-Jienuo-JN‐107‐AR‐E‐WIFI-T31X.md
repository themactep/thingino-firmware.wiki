# Jienuo JN-107-AR-E-WIFI

**New procurement: be careful - there is a new version of the camera which uses a board with T41 chip which is currently not supported.**

|Function|Chip|
|---|---|
|SoC | T31X|
|Sensor | SmartSens SC5235|
|Flash | 16MB (MD25Q128SIG)|
|WiFi | RTL8731BU|
|Ethernet | 100MBit|

Sensor is 5MP(2560x1920) with 15FPS.

# Flashing instructions:

* Hook up UART connection. Any 3,3V adapter works.
* Connect power supply and hit Ctrl+C to interrupt U-boot. The password is <strong>HI2105CHIP</strong>.
* Back-up original firmware (see U-Boot cheat sheet).
* Flash can via tftp (see U-Boot cheat sheet).
* **Important:** After flashing change the FPS in /etc/prudynt.cfg to 15

# UART connection possibilities:

## Pinout:
1.27mm pin header for UART connection is in place.

<img src="https://github.com/user-attachments/assets/d8f777e6-9108-4a1e-a667-779377994f10" width="650">

## Connection:

Some possible ways to connect.

<img src="https://github.com/user-attachments/assets/f8aec35b-47e5-4111-83a9-5ea5975bdc86" width="650">

<img src="https://github.com/user-attachments/assets/9a6dccd1-24da-4cca-878c-56ca66774668" width="650">

<img src="https://github.com/user-attachments/assets/c2b2f5bb-48b9-4245-8ac8-2aa4d75a6cc2" width="650">

## GPIO Pinout:

| Function|GPIO|remark|       
| --------|-----|-----|
| 11 | button | - |
| 57  |IRCUT2 | - |
| 58  |IRCUT1 | - |
| 59 | MMC card detect | - |
| 61 | WIFI power| active low |
| 62 | MMC power| active low |


* T31X ADC is connected to the LDR but currently not used by Thingino.

## Additional information:

Detailed pictures:

<img src="https://github.com/user-attachments/assets/79a0df4e-992c-43eb-b7fd-7aaeca6fd0fe" width="650">

<img src="https://github.com/user-attachments/assets/40bb6ca9-2c91-41e6-aefb-dab2cced9d8e" width="650">

<img src="https://github.com/user-attachments/assets/d1955c95-bc07-4fa7-b0bb-c143a189d322" width="650">

<img src="https://github.com/user-attachments/assets/0027d13a-2591-4c1e-9a05-e88a186b66cc" width="650">

Similar board in version 1.1:

<img src="https://github.com/user-attachments/assets/a60a3144-c0df-44e4-be71-75d68ed47378" width="650">

## Reference to manufacturer

Manufacturers reference: NST-IPT5X-W; As of May 2025 board can be found on the manufacturers website: https://www.enster.com/products-detail-3412275



