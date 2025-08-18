## What You’ll Need
- **DSD TECH SH-U09BL USB to UART adapter** (or any 3.3V UART adapter)
- **Minicom** (Linux) or another serial terminal program that supports **YMODEM**
- **Firmware file:** `thingino-wyze_vdb1_t31x_sc4236_rtl8189ftv.bin`

Rename it for convenience:
```bash
mv thingino-wyze_vdb1_t31x_sc4236_rtl8189ftv.bin thingino.bin
```

---

## 1. Connect the UART Adapter
- **TX → RX pad** on the PCB
- **RX → TX pad** on the PCB
- **GND → GND**
- ⚠️ **Do NOT connect VCC** — power the doorbell using its normal power source

**UART pad location:**


<img width="455" height="619" alt="image" src="https://github.com/user-attachments/assets/ffe44207-0656-4708-83d3-c1cfd924933e" />

---

## 2. Set Up Minicom
Start Minicom:
```bash
sudo minicom -D /dev/ttyUSB0 -b 115200
```
- Replace `/dev/ttyUSB0` with your adapter’s device path
- Baud rate: **115200**
- Settings: **8N1, no flow control**

---

## 3. Interrupt Boot
- Power on the doorbell while watching the Minicom output
- Rapidly press **ESC** when text starts scrolling
- You should see:
  - Login prompt → **u: root, p: thingino**
  - Password change prompt
  - Bootloader prompt → `isvp_t31#`

---

## 4. Send Firmware via YMODEM
In Minicom:
- Press **Ctrl+A**, then **S**
- Choose **YMODEM**
- Select **thingino.bin**
- Wait for the transfer to finish

---

## 5. Confirm Firmware Size
At the bootloader:
```bash
isvp_t31# echo ${filesize}
```
Expected output:
```
01000000   # (hex) = 16,777,216 bytes
```

---

## 6. Flash to NOR
Run:
```bash
isvp_t31# sf probe
isvp_t31# sf update 0x80600000 0x000000 ${filesize}
isvp_t31# reset
```

---

## 7. Enable Wi-Fi
Clean up:
```bash
killall wpa_supplicant 2>/dev/null
killall udhcpc 2>/dev/null
ip addr flush dev wlan0
ip link set wlan0 up
```

Generate a minimal config:
```bash
wpa_passphrase "SSID" "PASSWORD" > /etc/wpa_supplicant.conf
```

---

## 8. Get IP & Open Web Interface
Check IP:
```bash
ip addr show wlan0
```

Open in a browser:
```
http://{wifi_ip_of_doorbell}
```

This will display the **Initial Configuration Page**:

<img width="489" height="1075" alt="image" src="https://github.com/user-attachments/assets/5d20913a-b9fa-434b-af76-a3d140adddda" />
