What You’ll Need
• DSD TECH SH-U09BL USB to UART adapter (or any 3.3V UART adapter)
• Minicom (Linux) or another serial terminal program that supports YMODEM
• Firmware file:
  thingino-wyze_vdb1_t31x_sc4236_rtl8189ftv.bin
  Rename it to thingino.bin to make typing easier:
  mv thingino-wyze_vdb1_t31x_sc4236_rtl8189ftv.bin thingino.bin
1. Connect the UART Adapter
• Connect TX on the adapter → RX pad on the PCB
• Connect RX on the adapter → TX pad on the PCB
• Connect GND to GND
• Do NOT connect VCC — power the doorbell using its normal power source
The UART pads are here

<img width="455" height="619" alt="image" src="https://github.com/user-attachments/assets/ffe44207-0656-4708-83d3-c1cfd924933e" />

2. Set Up Minicom
sudo minicom -D /dev/ttyUSB0 -b 115200
• Replace /dev/ttyUSB0 with your adapter's device
• Baud rate: 115200
• 8N1, no flow control
3. Interrupt Boot
• Power on the doorbell while watching the minicom output
• Rapidly press ESC on your keyboard when you see text scrolling by
• It should ask for username and password (u: root – p: thingino)
• It should ask you to change your password here
• When you see the bootloader prompt (usually isvp_t31#)
4. Confirm size and flash to SPI
isvp_t31# echo ${filesize}
You want to see 01000000 (hex) = 16,777,216 bytes.
5. Send Firmware via YMODEM in Minicom
• Press Ctrl+A, then S in minicom
• Choose YMODEM
• Select thingino.bin
• Wait for the transfer to complete
6. Program the NOR flash
isvp_t31# sf probe
isvp_t31# sf update 0x80600000 0x000000 ${filesize}
isvp_t31# reset
7. Enable the Wi-Fi connection
Setup a Clean slate:
killall wpa_supplicant 2>/dev/null
killall udhcpc 2>/dev/null
ip addr flush dev wlan0
ip link set wlan0 up

Generate a minimal config (only a network block):
wpa_passphrase "SSID" "PASSWORD" > /etc/wpa_supplicant.conf

Make sure this AP is 2.4GHz only.

8. Find the IP and open the web interface

Run:
ip addr show wlan0

Then open in a browser:
http://{wifi_ip_of_doorbell}
This will open the Initial configuration page.
<img width="489" height="1075" alt="image" src="https://github.com/user-attachments/assets/5d20913a-b9fa-434b-af76-a3d140adddda" />
