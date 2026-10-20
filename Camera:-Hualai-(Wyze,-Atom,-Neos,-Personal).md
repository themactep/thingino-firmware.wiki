Thingino supports a variety of Wyze / Atom / Personal branded Hualai based ODM devices. 

## Supported Features

- **Spotlight Control**: Supported (Note: This is specifically for the spotlight, not the floodlight)
- **Doorbell Chime**: Supported
- **Garage Door Controller**: Not supported yet
- **Floodlight**: Not supported yet

> [!IMPORTANT]
> Beginning with the Wyze Cam Pan 3, Wyze has implemented secure boot on their SoC chips. For more details, please refer to the [Secure Boot](https://github.com/themactep/thingino-firmware/wiki/Supported-Cameras#secure-boot-and-camera-soc-security) section.  

> [!WARNING]
> **Wyze Cam Pan v3:** GitHub release downloads and thingino.com website builds will NOT boot on this camera — the SPL dies right after clock init. Secure-boot locked devices need current **master** branch builds. Use the [Image Builder](https://image-builder.thingino.com/) with branch `master` and model `wyze_campan3_t31x_gc2053_atbm6031`. Confirmed working 2026-10-12.

### UART

The Wyze Cam Pan v3 exposes its serial console on the **J1** 3-pin header — unpopulated (no pins installed), at the bottom-left corner of the board directly below the **J5** connector:

| Pin | Function |
|-----|----------|
| Nearest J5 | RX (presumed, unconfirmed) |
| Center | GND |
| Outer (away from J5 connector) | TX |

Connect adapter RX to TX and adapter GND to GND — TX alone is enough for console output. Settings: 115200 8N1. Do NOT connect the adapter's VCC.

Don't confuse J1 with the white **J5** connector above it — that's the ribbon-cable header for the pan base/motor board, not serial. An alternative ground reference is available at the labeled **GND via** in the top-right corner of the board. The **BOOTSEL** pads (bottom-right corner) are a boot-mode strap, not serial.

### USB boot via OTG adapter (no flash-chip shorting)

The Pan v3 can enter USB boot (cloner) mode without touching the flash chip — but **not** through its external power pigtail:

> [!WARNING]
> The external micro-USB **pigtail is power-only** — it carries no data lines, so an OTG adapter plugged into it will never enumerate. The data-capable connector is **inside the pan base**.

Procedure (confirmed by gtxaspec, 2026-10-20):

1. Remove the oval base/stand cover from the pan base
2. Unplug the power pigtail from its internal connector
3. Plug a micro-USB OTG adapter (ID pin grounded, data lines intact) **directly into that internal base connector** — not into the pigtail's connector — and run a USB A-to-A data cable from the adapter to your computer
4. With the camera unpowered, connect the cable so it powers up from the PC — the boot ROM drops into USB boot mode ("Ingenic USB Boot Device")
5. Open the Web Flasher, make a full backup, then flash

No full disassembly needed — the base cover comes off without touching the pan assembly or board. The flash-pin short method below remains the fallback.

### Disassembly

Tips from a community member who flashed two Pan v3 units:

- **Heat the front face of the camera before prying.** It softens the adhesive and the faceplate comes up far more easily.
- **You do not need to disconnect any internal cables.** Remove the four screws securing the first (pan) assembly, then the two screws holding the camera board behind it. Gently pull the assembly out and untwist the ribbon cables just enough to reach the SPI flash chip — much less rework than unplugging and re-seating the connectors.

With the flash chip exposed, follow the pin-short procedure in [Unbricking](https://github.com/themactep/thingino-firmware/wiki/Unbricking) to force the boot ROM into USB DFU mode: locate pin 1 at the chip's dot marker, then short pins 5 and 6 while applying power.

### Installation

Thingino has great support for the Wyze Cam V2 and Wyze Cam V3.

> [!CAUTION]
> If you don't perform a full backup of your camera's flash storage, installation on Wyze devices is a one-way process. Without a backup, you won't be able to restore Wyze services on the device, ever. The flash storage holds your unique information needed to connect to the Wyze cloud.

1. Follow the steps in [Getting Started](https://github.com/themactep/thingino-firmware/wiki/Getting-Started) to install Thingino.
1. Configure the camera with the following settings to best mimic stock behavior by editing ``/etc/prudynt.conf`` and rebooting:
   * Motion Settings:
     * sensitivity: 8

Alternatively, we have personally tested the following devices and can confirm their functionality. The documentation provided below is for reference:

### Device Info

| MODEL     | FCC ID         | PCB VER                           |  SoC  | WIFI             |
|-----------|----------------|-----------------------------------|-------|------------------|
| WYZEC2    | 2ANJHWYZEC2    | 2019-06-38                        | T20X  | SDIO: RTL8189FTV |
| WYZECP1   | 2ANJHHWYZECP1  | DF3-IFPM01 V1.4                   | T20X  | SDIO: RTL8189ES  |
| WYZEC3    | 2AUIUWYZEC3    | WYZEV3_T31GC2053 V1.4_20201010    | T31ZX | SDIO: RTL8189FTV |
| WYZEC3    | 2AUIUWYZEC3A   | WYZEV3_T31GC2053 V1.2_20200715    | T31X  | SDIO: RTL8189FTV |
| WYZEC3    | 2AUIUWYZEC3A   | WYZEV3_T31GC2053 V2.02_20210523   | T31ZX | SDIO: ATBM6031   |
| WYZEC3    | 2AUIUWYZEC3A   | WYZEV3_T31GC2053 V2.03_20211206   | T31X  | SDIO: ATBM6031   |
| WYZEC3    | 2AUIUWYZEC3B   | WYZEV3_T31GC2053 V2.02_20210523   | T31ZX | SDIO: RTL8189FTV |
| WYZEC3    | 2AUIUWYZEC3B   | WYZEV3_T31GC2053 V2.03_20211206   | T31X  | SDIO: RTL8189FTV |
| WYZEC3    | 2AUIUWYZEC3F   | WYZEV3_T31AGC2053 V3.2_20210714   | T31AL | SDIO: ATBM6031   |
| WVDBV1    | 2AUIUWVDB1A    | WYZEDB3_MB_T31_2.2                | T31X  | SDIO: RTL8189FTV |
| WVDWDV2   | 2AUIUWVDWDV2   | WYZE_DOORBELL_V2_PWR_V2.5         | T31X  | SDIO: ATBM6031 |
| WYZECP2   | 2AUIUWYZECP2   | DF3-MCU-S01-V2.2                  | T31X  | SDIO: ATBM6031   |
| WYZECPAN3 | 2AUIUWYZECPAN3 | WYZE PAN V3 MB V 1.3              | T31X  | SDIO: ATBM6031   |
| ATOMCAM2  |                | V3C_T31GC2063 V1.1_202001110      | T31ZX | SDIO: ATBM6031   |
| PERSONALCAM  |           |                                | T31X    | SDIO: ATBM6031   |

GPIO:

| MODEL     | IRCUT1 | IRCUT2 | IR LED1 | IR LED2 | WIFI   | LED1   | LED2   | SPEAKER | TF_EN  | TF_CD  | SD_ABLE | SD_PWR |BUTTON1 | BUTTON2 | SUB1G  | USB    |
|-----------|--------|--------|---------|---------|--------|--------|--------|---------|--------|--------|---------|--------|--------|---------|--------|--------|
| WYZEC2    | GPIO25 | GPIO26 | GPIO49  |         | GPIO62 | GPIO38 | GPIO39 | GPIO63  | GPIO54 | GPIO48 | GPIO47  |        | GPIO46 |         |        | GPIO47 |
| WYZECP1   | GPIO26 | GPIO25 | GPIO49  |         | GPIO62 | GPIO38 | GPIO39 | GPIO63  | GPIO54 | GPIO48 | GPIO47  |        | GPIO46 |         |        | GPIO47 |
| WYZEC3    | GPIO53 | GPIO52 | GPIO47  | GPIO49  | GPIO57 | GPIO38 | GPIO39 | GPIO63  | GPIO50 | GPIO62 | GPIO48  |        | GPIO51 |         |        |        |
| WYZEDBV1  | GPIO53 | GPIO52 | PWM2    |         | GPIO57 | GPIO38 | GPIO39 | GPIO58  |        |        | GPIO62  |        | GPIO06 | GPIO07  | GPIO61 |        |
| WYZECP2   | GPIO49 | GPIO50 | GPIO60  |         | GPIO58 | GPIO38 | GPIO39 | GPIO07  | GPIO47 | GPIO48 | GPIO54  |        | GPIO06 |         |        |        |
| WYZECPAN3 |        |        |         |         |        |        |        |         |        |        |         |        |        |         |        |        |
| WYZEC3PRO | GPIO118| GPIO119| GPIO66  | GPIO67  | GPIO57 | GPIO105| GPIO106| GPIO63  | GPIO58 | GPIO70 | GPIO71  | GPIO121| GPIO107|         |        |        |
| WVOD2     |        |        |         |         |        |        |        |         |        |        |         |        |        |         |        |        |
| ATOMCAM2  | GPIO53 | GPIO52 | GPIO26  |         | GPIO57 | GPIO38 | GPIO39 | GPIO63  | GPIO50 | GPIO59 | GPIO48  |        | GPIO51 |         |        | GPIO47 |
| PERSONALCAM  |        |        | GPIO14  |         | GPIO?? | GPIO47 | GPIO48 | GPIO63  | GPIO50 | GPIO59 | GPIO39  |        |        |         |        |        |

MOTORS: 
| MODEL     | HST1   | HST2   | HST3   | HST4   | VST1   | VST2   | VST3   | VST4   | HMAX | VMAX  | MAX SPEED |
|-----------|--------|--------|--------|--------|--------|--------|--------|--------|------|-------|-----------|
| WYZECP1   | GPIO54 | GPIO53 | GPIO52 | GPIO51 | GPIO75 | GPIO76 | GPIO79 | GPIO80 | 2590 | 720   | 900       |
| WYZECP2   | GPIO52 | GPIO53 | GPIO57 | GPIO51 | GPIO59 | GPIO61 | GPIO62 | GPIO63 | 2540 | 720   | 900       |
| WYZECPAN3 | GPIO52 | GPIO53 | GPIO57 | GPIO51 | GPIO59 | GPIO61 | GPIO62 | GPIO63 | 3050 | 1550   | 900       |
| PERSONALCAM | GPIO54 | GPIO51 | GPIO49 | GPIO57 | GPIO60 | GPIO61 | GPIO62 | GPIO63 | 2130 | 1600  | 900       |
