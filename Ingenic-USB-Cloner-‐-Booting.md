Some Ingenic-based devices can enter "USB Cloner Mode" without requiring disassembly, by utilizing specific cable adapters. This guide explains how to achieve this setup and streamline the process of flashing firmware or recovering your device.

---

#### Prerequisites

1. **Micro-USB OTG Adapter**
   - A Micro-USB to USB-A adapter is required. This adapter enables the device to act as a USB host.  
   Example image:  
   ![Micro-USB OTG Adapter](https://github.com/user-attachments/assets/22fe85bb-3a66-4dc7-b0fb-23733ec6ecc8)

2. **USB-A to USB-A Cable**
   - This cable has identical USB-A connectors on both ends and is used to connect the OTG adapter to your computer.  
   Example image:  
   ![USB-A to USB-A Cable](https://github.com/user-attachments/assets/ccf6c22d-9fc9-4b19-98ed-053602ced71f)

---

#### Steps to Boot into USB Cloner Mode

1. **Prepare the Cables:**
   - Attach the Micro-USB OTG adapter to your device’s Micro-USB port.
   - Connect one end of the USB-A to USB-A cable to the OTG adapter and the other end to your computer.

2. **Connect the Device:**
   - Once the cables are connected, the device will power on.
   - The device should automatically enter USB Cloner Mode.

3. **Verify the Connection:**
   - Check that your computer detects the device in cloner mode. If it does, you are ready to proceed.

---

#### Follow the Cloner Guide

After the device is in USB Cloner Mode, follow the instructions outlined in the [[Ingenic USB Cloner Guide](https://github.com/themactep/thingino-firmware/wiki/Ingenic-USB-Cloner)](https://github.com/themactep/thingino-firmware/wiki/Ingenic-USB-Cloner). You can skip the step that requires shorting pins on the chip, as this cable setup bypasses the need for it.

---

#### Notes

- This method works for devices equipped with a Micro-USB port and supported by the Ingenic USB Cloner utility.
- Ensure that you use good cables and adapters to avoid connection issues.

By using these cable adapters, you can save time and avoid the hassle of opening your device to short pins for cloner mode access.