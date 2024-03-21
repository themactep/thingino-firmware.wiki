## Supported Cameras

| Camera Make and Model    | SoC   | Sensor  | Wi-Fi      | Flash | Config
|--------------------------|-------|---------|------------|-------|------------------------------------
| ATOM Cam 2               | T31X  | GC2053  | ATBM6031   |  16MB | t31x_gc2053_atbm6031_defconfig
| Cinnado D1               | T31L  | SC2336  | ATBM6031   |   8MB | t31l_sc2336_atbm6031_defconfig
| Litokam C1               | T31L  | SC2336  | ATBM6012B  |   8MB | t31l_sc2336_atbm6012b_defconfig
| PrimeCables 08361        | T21Z  | SC2300  | RTL8188FTV |   8MB | t21z_sc2300_rtl8188ftv_defconfig
| Wansview K5              | T21N  | OV2735b | MT7601STA  |   8MB | t21n_ov2735b_mt7601u_defconfig
| Wyze Cam Pan 1           | T20X  | JXF22   | RTL8189ETV |  16MB | t20x_jxf22_rtl8189ftv_defconfig
| Wyze Cam 2               | T20X  | JXF23   | RTL8189FTV |  16MB | t20x_jxf23_rtl8189ftv_defconfig
| Wyze Cam Pan 2           | T31X  | GC2053  | ATBM6032   |  16MB | t31x_gc2053_atbm6032_defconfig
| Wyze Cam 3               | T31AL | GC2053  | ATBM6031   |  16MB | t31al_gc2053_atbm6031_defconfig
| Wyze Cam 3               | T31X  | GC2053  | ATBM6031   |  16MB | t31x_gc2053_atbm6031_defconfig
| Wyze Cam 3               | T31X  | GC2053  | RTL8189FTV |  16MB | t31x_gc2053_rtl8189ftv_defconfig
| Xiaomi MJSXJ03HL         | T31N  | JXQ03p  | RTL8189FTV |  16MB | t31n_jxq03p_rtl8189ftv_defconfig

## Work-in-Progress Cameras

| Camera Make and Model    | SoC   | Sensor  | Wi-Fi      | Flash | Config
|--------------------------|-------|---------|------------|-------|-------------------------------------
| Cinnado D1               | T23L  | SC2336  | ATBM6012B  |   8MB | t31lc_sc2336_atbm6012b_defconfig
| ESCAM G16                | T21N  | JXH62   | MT7601U    |   8MB | 
| Galayou G2               | T31LC | SC2336  | ATBM6012B  |   8MB | 
| Galayou G7               | T31LC | SC2336  | ATBM6012B  |   8MB | 
| PrimeCables 08361 PTZ    | T21Z  | SC2300  | RTL8188FTV |   8MB | t21z_sc2300_rtl8188ftv_defconfig
| Wansview W6              | T21N  | OV2735b | ETL8188FTV |   8MB | t21n_ov2735b_8188fu_defconfig
| Xiaomi MJSXJ03HL         | T31L  | JXQ03p  | RTL8189FTV |  16MB | t31l_jxq03p_rtl8189ftv_defconfig

__Want to see more cameras on this list? Send us your hardware samples.__

## Camera configuration

Getting the camera up and running requires some initial setup of bootloader environment.

Find your camera model in [/environment/][envdir] directory, copy its configuration file and save it as `uEnv.txt`.
Replace the `wlanssid` and `wlanpass` values with your wireless network credentials.
Copy the file to an SD card, insert the card into your camera and reboot.

### Bootloader environment explained

#### Hardware Settings

- `gpio_default` - List of default GPIO states on boot. each position consists of the GPIO number followed by the desired state:
  - `O` - Output, High
  - `o` - output, Low
  - `I` or `I` - Input
- `gpio_button` - GPIO pin for reset button
- `gpio_led_r` - GPIO pin for red LED
- `gpio_led_g` - GPIO pin for green LED
- `gpio_led_b` - GPIO pin for blue LED
- `gpio_led_y` - GPIO pin for yellow LED
- `gpio_mmc_cd` - GPIO pin for MMC card detection
- `gpio_mmc_power` - GPIO pin to control power to MMC
- `gpio_usb_en` - GPIO pin to control power to USB 
- `gpio_speaker` - GPIO pin to contol power to speaker

#### Night Mode

- `day_night_min` - Gain value to switch to day mode
- `day_night_max` - Gain value to switch to night mode
- `gpio_ircut` - GPIO pins for IRCUT driver, can be one or two pins, depending on drive type
- `gpio_ir850` - GPIO pin for 850nm IR LEDs 
- `gpio_ir940` - GPIO pin for 940nm IR LEDs
- `gpio_whled` - GPIO pin for white light LEDs

#### Pan and tilt motors

- `gpio_motor_h` - GPIO pins for horizontal (pan) motors
- `gpio_motor_v` - GPIO pins for vertical motion (tilt) motors
- `motor_maxstep_h` - Maximum number of microsteps for pan motor
- `motor_maxstep_v` - Maximum number of microsteps for tilt motor

#### Wireless networking

- `gpio_wlan` - GPIO pin to control power to wireless card
- `wlandev` - Wireless card driver
- `wlanssid` - Wireless network name
- `wlanpass` - wireless network password

#### Ethernet networking

- `ethaddr` - MAC address for Ethernet interface
- `disable_eth` - Disable Ethernet networking for faster boot on Wi-Fi only cameras

#### Miscellaneous

- `disable_watchdog` - Disable system watchdog
- `enable_updates` - Enable virtual partitions used for firmware upgrades
- `hostname` - Host name to use when connecting to a network
- `timezone` - Timezone, set from Web UI so you don't need to edit it directly
- `sshkey_ed25519` - backup of ssh key

[envdir]: https://github.com/themactep/thingino-firmware/tree/master/environment
[atomcam2]: https://www.atomtech.co.jp/products/atomcam2
[cabpc08361]: https://www.primecables.ca/p-397950-cab-pc-08361-smart-security-camera-ptz-360-2-way-audio-night-vision-motion-detection-cloud-storage-sd-card
[cinnadod1]: https://www.cinnado.com/D1
[escamg16]: http://www.escam.cn/product/84-en.html
[galayoug2]: https://www.galayou-store.com/G2
[galayoug7]: https://www.galayou-store.com/G7
[litokamc1]: https://litokam.com/products/litokam-c1
[wansviewk5]: https://www.wansview.com/K5_4pack
[wyzec3]: https://www.wyze.com/products/wyze-cam
[xmi1]: https://www.mi.com/global/product/mi-camera-2k-magnetic-mount