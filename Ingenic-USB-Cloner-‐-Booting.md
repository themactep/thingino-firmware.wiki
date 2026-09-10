Some Ingenic-based devices can enter "USB Cloner Mode" without requiring disassembly, by utilizing specific cable adapters. This guide explains how to achieve this setup and streamline the process of flashing firmware or recovering your device.

---

#### Prerequisites

1. **Micro-USB OTG Adapter**
   - A Micro-USB to USB-A OTG adapter is required. This adapter triggers the special boot mode in the SoC.  
   Example image:  
   ![Micro-USB OTG Adapter](https://github.com/user-attachments/assets/f3cc6e14-5bb1-4b59-a5a0-e50f62817d79)

2. **USB-A to USB-A Cable**
   - This cable has identical USB-A connectors on both ends and is used to connect the OTG adapter to your computer.  
   Example image:  
   ![USB-A to USB-A Cable](https://github.com/user-attachments/assets/a342296f-bf1f-4d50-ba15-bc4cbca36eaa)

---

#### Steps to Boot into USB Cloner Mode

> [!IMPORTANT]
> A standard USB to Micro-USB cable will **NOT** work.

1. **Prepare the Cables:**
   - Attach the Micro-USB OTG adapter to your device’s Micro-USB port.
   - Connect one end of the USB-A to USB-A cable to the OTG adapter and the other end to your computer.

2. **Connect the Device:**
   - Once the cables are connected, the device will power on.
   - The device should automatically enter USB Cloner Mode.

3. **Verify the Connection:**
   - Check that your computer detects the device in cloner mode. If it does, you are ready to proceed.

Video of the process:
https://www.youtube.com/shorts/sRiBUtaGxl4

---

#### Follow the Cloner Guide

After the device is in USB Cloner Mode, follow the instructions outlined in the [Ingenic USB Cloner Guide](https://github.com/themactep/thingino-firmware/wiki/Ingenic-USB-Cloner). You can skip the step that requires shorting pins on the chip, as this cable setup bypasses the need for it.

---

#### Notes

- This method works for devices equipped with a Micro-USB port and supported by the Ingenic USB Cloner utility.
- Ensure that you use good cables and adapters to avoid connection issues.
- Disable 'forced reboot' in Cloner settings unless you want Cloner to continue to cycle (Cloner will reboot the device when its completed operations, which starts Cloner Boot mode again and continue cycling until you stop the Cloner manually or unplug the device.

By using these cable adapters, you can save time and avoid the hassle of opening your device to short pins for cloner mode access.

#### Devices

Units confirmed to support USB Cloner Mode via OTG:

- Eufy Outdoor E210, Indoor E220, Indoor C120
- Wyze Pan v2
- Wyze Doorbell V1
- Wyze Video Doorbell 2 — eFuse-locked, see the [camera page](https://github.com/themactep/thingino-firmware/wiki/Camera:-Wyze-Video-Doorbell-2); back up the stock flash before writing

Units we know the OTG method  DOES NOT work on:

- Wyze Cam V2/NEOS SmartCam
- Wyze Cam V3
