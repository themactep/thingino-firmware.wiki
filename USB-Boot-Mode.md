Every Ingenic SoC has a permanent recovery mode built into the chip itself, called **USB boot mode**. In this mode the camera shows up as a USB device on your computer, and flashing tools like the [Web Flasher](https://webflash.thingino.com/) and [thingino-dfu](https://github.com/wltechblog/thingino-dfu) can read and write the camera's flash chip directly. No disassembly of the flash chip, no soldering, no serial adapter.

Because it lives in the chip's boot ROM, USB boot mode always works, even on a completely "bricked" camera with corrupted or erased firmware. It is the standard way to install thingino and to recover a device.

> [!NOTE]
> Older guides call this "Cloner mode" or "USB Cloner mode". It is the exact same mode; only the tools have changed. Cloner is the legacy method and is no longer officially supported.

## What you need

- A USB cable that fits your camera's port (or a soldered connection, see [tips](#tips) below)
- A computer with a free USB port

> [!IMPORTANT]
> Some cameras have power-only USB ports with no data lines connected. If your device is never detected no matter what you try, see the [tips](#tips) section.

## Entering USB boot mode

There are three ways to get a camera into USB boot mode. Start with the first one that applies to your device.

### Method 1: Blank flash (automatic)

If the flash chip is blank, erased, or the bootloader is corrupted, the SoC finds nothing to boot and drops into USB boot mode **by itself**. Just connect the camera to your computer via USB.

This is why a "bricked" camera is usually easy to recover: it is already waiting for you in USB boot mode.

### Method 2: OTG adapter (no disassembly, some devices)

Some cameras with a Micro-USB port enter USB boot mode when powered through an OTG adapter. No opening of the case required.

You need a **Micro-USB OTG adapter** and a **USB-A to USB-A cable**:

![Micro-USB OTG Adapter](https://github.com/user-attachments/assets/f3cc6e14-5bb1-4b59-a5a0-e50f62817d79)
![USB-A to USB-A Cable](https://github.com/user-attachments/assets/a342296f-bf1f-4d50-ba15-bc4cbca36eaa)

> [!IMPORTANT]
> A standard USB to Micro-USB cable will **NOT** work for this method.

1. Attach the OTG adapter to the camera's Micro-USB port
2. Connect the USB-A to USB-A cable between the OTG adapter and your computer
3. The camera powers on and enters USB boot mode automatically

Video of the process: https://www.youtube.com/shorts/sRiBUtaGxl4

Devices confirmed to work with the OTG method:

- Eufy Outdoor E210, Indoor E220, Indoor C120
- Wyze Pan v2
- Wyze Doorbell V1

Devices where the OTG method does **not** work (use Method 3 instead):

- Wyze Cam V2 / NEOS SmartCam
- Wyze Cam V3

### Method 3: Shorting the flash chip (works on any NOR device)

The universal method: briefly short two pins of the flash chip while plugging the camera in. This makes the first boot attempt fail, so the SoC falls back to USB boot mode.

Locate the flash memory chip on the camera circuit board. Typically this is a square chip with 8 pins labeled _25Q64_ or _25Q128_, rarely _25L64_ or _25L128_. If you have trouble locating the chip, take some pictures of both sides of your board and reach out to our [[community|Resources-and-Links#information]] for assistance.

SOIC8 pins are numbered 1 to 8 counter-clockwise around the chip, starting from pin 1 at the corner marked with the embossed or drawn dot. Pins 5 and 6 are the two pins on the corner diagonally opposite that dot.

![](https://thingino.com/a/flash-chip-dot.png)

1. Make sure the camera is completely unplugged
2. Connect the USB cable to the camera, but leave the computer end disconnected
3. Short-circuit **pins 5 and 6 of the flash chip** with a small metal object, such as a screwdriver or tweezers

![](https://thingino.com/a/flash-chip-short.png)

4. While maintaining the short, connect the USB cable to the computer
5. Wait about 1-2 seconds, then release the short

> [!CAUTION]
> Short pins 5 and 6 **on the flash chip only**, not on the SoC or any other chip. Do not try to short-circuit any random chip! It will most likely burn your camera circuit.

## Checking the connection

A camera in USB boot mode identifies itself as an **Ingenic USB Boot Device** (USB ID `a108:c309`).

On Linux, run `sudo dmesg | tail` after plugging in. You should see something like:

```
usb 3-3.1: New USB device found, idVendor=a108, idProduct=c309, bcdDevice= 1.00
usb 3-3.1: Product: USB Boot Device
usb 3-3.1: Manufacturer: Ingenic
```

On Windows, check Device Manager for a new device. Note that Windows needs a one-time driver install before flashing tools can use the device: run [Zadig](https://zadig.akeo.ie/) and install the **WinUSB** driver. See the [Windows Setup](https://github.com/wltechblog/thingino-dfu#windows-setup) guide for details. If the old Ingenic vendor driver (`libusb0`) is installed, remove it first; it is not compatible with the current tools.

In the [Web Flasher](https://webflash.thingino.com/), the camera simply appears in the device list after you click **Connect**.

If nothing shows up, unplug, and repeat the method. With Method 3, the timing of the short takes a couple of tries for most people.

## Next step: flash your firmware

Once the camera is in USB boot mode, you are ready to install thingino:

- **[Web Flasher](https://webflash.thingino.com/)**: flash straight from your browser (Chrome or Edge), no software to install
- **[thingino-dfu](https://github.com/wltechblog/thingino-dfu)**: command line tool for Linux, Windows, macOS, and Android

Both tools detect the SoC automatically, and both can make a full backup of your stock firmware before you write anything. **Make a backup first.**

## Tips

### Borrow a USB port from the WiFi module

If your camera has a USB wireless module, the camera's own USB port is most likely power-only and cannot be used. You can make a makeshift connection by borrowing the USB data wires from the wireless module. Locate the `DP/D+` and `DN/D-` pads on the USB wireless module and solder the data wires from a stripped USB cable to them, like shown below.

<a href="https://github.com/user-attachments/assets/3ba22645-a9c4-408d-97aa-b475774d5568">
  <img src="https://github.com/user-attachments/assets/3ba22645-a9c4-408d-97aa-b475774d5568" width="320" alt="USB wifi module pins">
</a>

### Force USB boot mode from a running system (advanced)

If you have shell access to a running system, you can erase the bootloader so the SoC drops into USB boot mode on the next power-up (see Method 1).

> [!CAUTION]
> This is irreversible until you flash new firmware. Only do this if you intend to reflash the device immediately, and know how to recover it.

From a U-Boot shell:
```
sf probe; sf erase 0 +1; reset
```

From a Linux shell:
```
flash_eraseall /dev/mtd0 && restart -f
```

## Legacy: cloner

The old flashing method, [[Ingenic USB Cloner|Ingenic-USB-Cloner]], used this same USB boot mode with Ingenic's proprietary PC utility. Cloner is no longer officially supported; use the [Web Flasher](https://webflash.thingino.com/) or [thingino-dfu](https://github.com/wltechblog/thingino-dfu) instead.
