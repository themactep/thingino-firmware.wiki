# Wyze Video Doorbell 2

The Wyze Video Doorbell 2 flashes to Thingino **without any disassembly** — its USB port has data lines, so it can boot into USB Cloner (DFU) mode through an OTG adapter.

> [!IMPORTANT]
> This is only supported on the `master` branch - not `ciao`, so you will need to build manually from [Thingino Image Builder](https://image-builder.thingino.com/) or [locally](https://github.com/themactep/thingino-firmware/wiki/Building-from-sources).

## Hardware

| Component | Part |
|---|---|
| SoC | Ingenic T31X |
| Sensor | SmartSens SC301IoT |
| WiFi | ATBM6031 |
| Flash | 16 MB SPI NOR |

GPIO assignments for this board are listed in [Tech Info - Hardware](https://github.com/themactep/thingino-firmware/wiki/Tech-Info-‐-Hardware).

## Secure Boot

This device is eFuse-locked: the boot ROM verifies the bootloader before running it. Thingino handles this transparently — official release images ship with a bootloader patched for this device and boot normally on locked units. Do not flash bootloaders or full images built for other cameras; they will fail the signature check.

> [!IMPORTANT]
> **Back up the stock firmware before writing anything.** The device is eFuse-locked, so a full flash dump is the only practical way to return to stock Wyze firmware later. The Web Flasher's Read function creates this backup in the same session, before you flash.

## Required Materials

* Wyze Video Doorbell 2
* OTG adapter matching the doorbell's USB port
* USB-A to USB-A cable
* A genuine USB data cable (power-only cables will not work)

## Instructions

1. Retrieve the firmware image `thingino-wyze_vdb2_t31x_sc301iot_atbm6031.bin` from the [latest release](https://github.com/themactep/thingino-firmware/releases/latest/download/thingino-wyze_vdb2_t31x_sc301iot_atbm6031.bin), or build your own at the [image builder](https://image-builder.thingino.com/).
2. Follow the [USB Cloner Booting guide](https://github.com/themactep/thingino-firmware/wiki/Ingenic-USB-Cloner-‐-Booting) to connect the doorbell through the OTG adapter and enter USB Cloner Mode. No disassembly or pin shorting is needed.
3. Open the [Web Flasher](https://webflash.thingino.com/) in a Chromium-based browser and connect to the detected device.
4. Use **Read** to save a full backup of the stock flash to your computer. Keep this file safe — it is your only way back to stock Wyze firmware.
5. Use **Write** to flash the Thingino image from step 1.
6. When flashing completes, restore the doorbell to its normal power. It boots straight into Thingino and exposes a `THINGINO-` configuration WiFi access point.
