Three points to note when installing on Wyze Cam Pan V1:
1. Thingino assigns its own MAC address to the device. So if you reserved an ip address on your DHCP server for the stock Wyze camera, the camera running Thingino will be assigned a different ip address. I haven't tested this on other cameras but I would guess it is a feature of Thingino. You can re-assigned your original MAC address in Settings/Network after initial login.

2. If you install Thingino using Cloner in Windows, the Board option t20_sfc_nor_ddr2_full.cfg is not an option. I used t20_sfc_nor_writer_full.cfg with full success.

3. SSID and Password are both case-sensitive when connected Thingino to your wireless network.