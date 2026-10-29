From the author: I took photos of this all while using Claude via the app on my phone, to record the steps I was taking, via my voice as I was stripping it down and taking photos. It wrote the guide up for me below, and I ran thru it manually to confirm. I didn't have the patience any longer with this thing so I made the robots do the homework ;)

---

# Eufy Indoor Cam 2K Pan & Tilt (T8410X / "E220")

Written for people who want to install [Thingino](https://thingino.com) on this camera. Status of each statement is marked:
**[seen]** = visible in the photos, **[owner]** = read off the camera or its board by the owner, **[TODO]** = not yet confirmed.
Nothing in this guide has been flashed yet. The USB boot / flash-dump sections describe the intended procedure, not a tested result.

## 1. Identify your camera

| Item | Value |
|---|---|
| Product | eufy Indoor Cam 2K Pan & Tilt (also sold as Solo IndoorCam P24 / Indoor Cam E220) |
| Model label on the underside | `T8410X` **[seen]** (photo 02) |
| FCC ID | `2AOKB-T8410X` **[seen]** |
| Serial prefix | `T8410P...` (the "P" is part of the serial; it is not the model suffix) |
| Main board silkscreen | `T8410-Main 0.6 2021-07-05` **[seen]** (photos 08, 09) |
| SoC | Ingenic T31ZX **[owner]** (Thingino's list says T31X for the T8410X builds; the exact variant is read by `thingino-dfu --diag`) |
| Image sensor | SC3335 **[owner]** |
| Flash | Winbond **25Q256JVEQ**, 256 Mbit = 32 MB, leadless WSON-8 **[seen]** (photo 10) |
| Wi-Fi module | not identified (the owner's note said "BCM94309?"; Thingino's build names SYN4343) **[TODO]** |
| Stock firmware at the time | 2.3.2.4 (2026-06-01), the latest the Eufy app offered **[owner]** |

Thingino lists this model as camera #16 (`thingino-eufy_t8410x_t31x_sc3335_syn4343.bin`, release `firmware-2026-10-04`, 16 MB image). The other T8410X builds differ by sensor (SC3235, SC3336, SC3338): the sensor decides which build works, so confirm it first.

## 2. Tools and warnings

- Small Phillips screwdriver, a plastic pry tool, a phone for photos at every step.
- A fine metal tip or tweezers (see section 6), good light, magnification if you have it.
- Everything unplugged before you open it. Work on a non-conductive surface; touch a grounded object first (ESD).
- Opening the camera voids the warranty. Eufy states firmware cannot be rolled back, so **take a full flash backup before writing anything**.

## 3. Disassembly (as done on a T8410X)

> The photos show the result of each stage. Where the exact screw positions were not photographed, the step is marked **[TODO]**.

1. **Unplug the power cable.** The underside has a label and two grey rubber arcs (photo 02). The cover under it comes off to reveal the base board **[TODO: screw positions, probably under the rubber arcs]**.

   <img width="400" alt="02 underside label" src="https://github.com/user-attachments/assets/a72e7835-e66a-4236-b961-a52782ce7284" />

2. **Base cover interior** (photo 01): a small board with the **micro-USB power connector**, a flat ribbon cable (blue/orange) going up into the head, a multi-pin connector with the yellow/blue/red wires, a two-pin speaker connector and the speaker. The micro-USB is on this board, not on the main board.

   <img width="400" alt="01 base interior" src="https://github.com/user-attachments/assets/45de1927-70de-4067-addd-f98def329205" />

3. **Head and tilt bracket** (photo 03): the head sits in a white U-shaped bracket held by a Phillips screw at the top of the bracket **[TODO: confirm removal order]**.

   <img width="400" alt="03 head tilt bracket" src="https://github.com/user-attachments/assets/810105c6-bfc2-4c87-83c3-5dac72de0655" />

4. **Lifting the head off the body** (photo 04): the head comes away from the pan base with its black cable and ribbon still attached. Do not pull on the cables.

   <img width="400" alt="04 head lifted off body" src="https://github.com/user-attachments/assets/7bf4d33a-1504-4624-bcf1-522626b85187" />

5. **Pan axis** (photo 05): a single central Phillips screw holds the rotating pan mount in the body.

   <img width="400" alt="05 pan axis screw" src="https://github.com/user-attachments/assets/0ded35ae-da44-4752-a856-7eb07a4bf7a0" />

6. **Tilt motor** (photo 06): a small stepper motor (yellow/blue/red/black wires) is held by two screws on the back of the head, with the orange ribbon cable beside it.

   <img width="400" alt="06 tilt motor and ribbon" src="https://github.com/user-attachments/assets/dfccaba0-ec3f-40e2-87da-afde7e5eb139" />

7. **Rear shell** (photo 07): with the motor out of the way, the vented rear shell opens to show the main board in the head.

   <img width="400" alt="07 rear shell open" src="https://github.com/user-attachments/assets/fbb2e805-a1ca-4d03-a2c7-068cd2aa39b3" />

8. The main board is held by screws and by connectors for: motor ("MOTO", 5 pin), speaker (2 pin), microphone (2 pin), and the flat ribbon (FPC) to the base board **[TODO: exact screw count]**.

## 4. The main board

- **Side facing the microSD slot** (photo 08): microSD socket (its label carries the serial number, blurred here), large 1000 uF capacitor, the ribbon connector, the 5-pin "MOTO" connector, and the shielded area that carries the SoC and the Wi-Fi module (not opened). Test pads labelled `3V3`, `5V`, `GND`, `DP`, `DM` are visible near the ribbon connector.

  <img width="400" alt="08 main board SD side" src="https://github.com/user-attachments/assets/87f16132-075d-49ac-8d9e-8e2cd84470c0" />

- **Lens side** (photo 09): the lens, the ULN2803F motor driver, the speaker and microphone connectors, the **flash chip** to the right of the lens, and the UART pads along the bottom edge.

  <img width="400" alt="09 main board lens side" src="https://github.com/user-attachments/assets/9ba21ffb-5313-4c98-83c8-0bc6b108cf10" />

### Test pads (3.3 V logic)

| Pads | Where | Photo |
|---|---|---|
| `TXD`, `RXD`, `GND` (UART) | bottom edge of the lens side | 11 |
| `DM`, `DP`, `GND`, `5V` (USB) | near the ribbon connector on the microSD side | 12 |

<img width="400" alt="11 UART pads" src="https://github.com/user-attachments/assets/98530f4a-a816-4506-a059-4fc0f5eb6f61" />
<img width="400" alt="12 USB pads" src="https://github.com/user-attachments/assets/bbe7c4d0-153a-4242-852c-0dc6c0fb3364" />

### The flash chip and pins 5 and 6

Winbond 25Q256JVEQ, leadless, with the pad tips visible at the two short ends (photo 10). Pin 1 is at the dot; pins 1-4 run along one short end, pins 5-8 along the other, in the opposite direction. Photo 13 marks them: with the dot at the bottom left, **pin 5 is the rightmost pad on the top edge and pin 6 is the one beside it.** Pins 4 and 7 are the neighbours to avoid.

<img width="400" alt="10 flash chip closeup" src="https://github.com/user-attachments/assets/adf58773-be22-40a5-ad91-927c2c22f9c6" />
<img width="400" alt="13 flash pins 5 and 6" src="https://github.com/user-attachments/assets/e9e23853-b884-48b2-989a-8b2ffe240660" />

## 5. Getting the camera into USB boot mode

Two ways are described by the project, and neither was confirmed on this unit when this was written:

1. **OTG adapter, no case opening** (listed as working for the E210/E220/C120): power the camera only through a micro-USB OTG adapter plus a USB-A male-to-male cable to the computer. A plain micro-USB cable does **not** work: the camera simply boots its own firmware.
2. **Shorting pins 5 and 6 of the flash chip** while the USB cable is connected, then releasing after about 2 seconds (see section 4). Use a conductive fine tip; "ESD-safe" tweezers are often only static-dissipative and will not make a real short. Check with a continuity meter. Hold it for a second or two after plugging the cable into the computer, wait up to 30 seconds. It may need several tries.

On some USB 3 controllers the boot ROM fails to enumerate (`device descriptor read/64, error -71`); a USB 2.0 hub in between is the usual fix **[TODO: not verified on this unit]**.

## 6. Dumping the stock firmware (planned)

Thingino's own pages cover this camera family: the [E220 USB install page](https://github.com/themactep/thingino-firmware/wiki/Camera:-Eufy-E220-%E2%80%90-Ingenic-usb-firmware-installation), the [USB boot mode page](https://github.com/themactep/thingino-firmware/wiki/USB-Boot-Mode) and the [Ingenic USB Cloner page](https://github.com/themactep/thingino-firmware/wiki/Ingenic-USB-Cloner). The maintained command-line tool is [thingino-dfu](https://github.com/thingino/thingino-dfu-rs):

```
thingino-dfu -l                  # list Ingenic devices in boot mode
thingino-dfu --diag              # read-only: eFuse, serial, secure-boot state
thingino-dfu -r backup1.bin      # read the whole flash
thingino-dfu -r backup2.bin      # read it a second time; the two files must match (sha256sum)
```

Linux needs a udev rule for vendor id `a108` (the project README has it). Keep both backups on a second machine before any write.

## 7. Open items

- Confirm the sensor (SC3335 [owner]) and the Wi-Fi module on a second unit.
- Confirm the screw positions and removal order for steps 1-8.
- Confirm that the micro-USB on the base board carries USB data to the SoC (the project says the OTG method works on the E220; not tested here).
- Test pin 5-6 shorting, the `--diag` read-out, and a double flash read.
- Settle the flash size: the chip is 32 MB, the published image is 16 MB.
- Result of a first boot of the SC3335 build, including whether pan/tilt works.

Photos: serial numbers, MAC address and QR codes are blurred.

## Photo index

| # | Shows |
|---|---|
| 01 | Base cover inside: micro-USB board, ribbon, speaker |
| 02 | Underside label (serial, MAC and QR blurred) |
| 03 | Head in its tilt bracket, bracket screw |
| 04 | Head lifted off the pan base, cables still attached |
| 05 | Pan axis with the central screw |
| 06 | Tilt stepper motor and ribbon |
| 07 | Rear shell open, main board visible |
| 08 | Main board, microSD side (serial label blurred) |
| 09 | Main board, lens side, flash chip and UART pads |
| 10 | Winbond 25Q256JVEQ close-up |
| 11 | UART pads TXD / RXD / GND |
| 12 | USB pads DM / DP / GND |
| 13 | Pins 5 and 6 marked on the flash chip |
