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

## Bootloader Environment

Getting the camera up and running requires some initial setup of bootloader environment.

### Variables

*Hardware Settings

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

*Night Mode

- `day_night_min` - Gain value to switch to day mode
- `day_night_max` - Gain value to switch to night mode
- `gpio_ircut` - GPIO pins for IRCUT driver, can be one or two pins, depending on drive type
- `gpio_ir850` - GPIO pin for 850nm IR LEDs 
- `gpio_ir940` - GPIO pin for 940nm IR LEDs
- `gpio_whled` - GPIO pin for white light LEDs

*Pan and tilt motors

- `gpio_motor_h` - GPIO pins for horizontal (pan) motors
- `gpio_motor_v` - GPIO pins for vertical motion (tilt) motors
- `motor_maxstep_h` - Maximum number of microsteps for pan motor
- `motor_maxstep_v` - Maximum number of microsteps for tilt motor

*Wireless networking

- `gpio_wlan` - GPIO pin to control power to wireless card
- `wlandev` - Wireless card driver
- `wlanssid` - Wireless network name
- `wlanpass` - wireless network password

*Ethernet networking

- `ethaddr` - MAC address for Ethernet interface
- `disable_eth` - Disable Ethernet networking for faster boot on Wi-Fi only cameras

*Miscellaneous

- `disable_watchdog` - Disable system watchdog
- `enable_updates` - Enable virtual partitions used for firmware upgrades
- `hostname` - Host name to use when connecting to a network
- `timezone` - Timezone, set from Web UI so you don't need to edit it directly
- `sshkey_ed25519` - backup of ssh key

## Camera configuration

Find your camera model in the list below, copy its configuration and save it as `uEnv.txt`.
Replace the `wlanssid` and `wlanpass` values with your wireless network credentials.
Copy the file to an SD card, insert the card into your camera and reboot.

### ATOM Cam 2
```
gpio_default=18O 26o 38O 39O 48o 50i 51i 52o 53o 59i 62i 63o 25ID 26IDU
gpio_default_net=48o
gpio_button=51
gpio_mmc_power=48o
gpio_mmc_cd=59
gpio_wlan=57O
gpio_ircut=53 52
gpio_ir850=26
wlandev=atbm6031
wlanssid=thingino
wlanpass=thingino
disable_eth=true
enable_updates=true
```

### Cinnado D1 T31L
```
gpio_default=7O 8O 9o 11o 14i 16I 17I 18O 47O 49o 50I 58o 46o
gpio_button=14
gpio_wlan=47O
gpio_mmc_cd=50
gpio_ir940=11
gpio_ircut=58 57
gpio_motor_h=49 63 62 61
gpio_motor_v=52 53 64 59
motor_maxstep_h=3700
motor_maxstep_v=1000
day_night_min=5000
day_night_max=15000
osmem=43520K@0x0
rmem=22016K@0x2A80000
enable_updates=true
disable_eth=true
wlandev=atbm6031
wlanssid=thingino
wlanpass=thingino
```

### Litokam C1
```
gpio_default=6O 7O 8o 9O 10o 11o 14I 18O 42o 43o 49i 50o
gpio_wlan=6O
gpio_mmc_cd=49
gpio_ir850=50
gpio_led_g=8
gpio_led_r=9
gpio_ircut=11 10
day_night_min=5000
day_night_max=15000
enable_updates=true
disable_eth=true
wlandev=atbm6012b
wlanssid=thingino
wlanpass=thingino
```

### PrimeCables 08360
```
gpio_default=1i 18O 39I 47o 48I 49O 50I 52I 63o 73O 79o 80o
gpio_button=1
gpio_mmc_cd=52
gpio_ir850=73o
gpio_ircut=79 80
day_night_min=5000
day_night_max=15000
enable_updates=true
disable_eth=true
wlandev=8188fu
wlanssid=thingino
wlanpass=thingino
```

### Wansview K5
```
gpio_default=18O 39i 40o 47o 48i 49o 50i 52i 63O 64i 72O 73O 79o 80o
gpio_mmc_cd=52
gpio_led_r=72
gpio_led_b=73
gpio_ircut=79 80
wlandev=mt7601sta
wlanpass=thingino
wlanssid=thingino
day_night_min=5000
day_night_max=15000
disable_eth=true
enable_updates=true
```

### Wyze Cam Pan V1
```
gpio_default=18O 25o 26o 38o 39O 43I 46I 47o 48o 49o 51o 52o 53o 54o 62O 64i 75o 76o 79o 80o
gpio_default_net=48o
gpio_ircut=25 26
gpio_ir940=49
gpio_mmc_cd=43
gpio_mmc_power=48o
gpio_wlan=62O
gpio_led_y=38
gpio_led_b=39
gpio_usb_en=47
gpio_speaker=63
gpio_motor_h=51 52 53 54
gpio_motor_v=75 76 79 80
motor_maxstep_h=2590
motor_maxstep_v=710
day_night_min=5000
day_night_max=15000
enable_updates=true
disable_eth=true
wlandev=8189fs
wlanssid=thingino
wlanpass=thingino
osmem=94M@0x0
rmem=22M@0x5E00000
ispmem=11M@0x7400000
```

### Wyze Cam V2
```
gpio_default=18O 38o 39O 43I 46I 47o 48o 49o 51o 52o 53o 54o 57i 58i 59i 63o 64i
gpio_default_net=48o
gpio_ircut=25 26
gpio_ir850=49
gpio_mmc_cd=43 
gpio_mmc_power=48o
gpio_wlan=62O
disable_eth=true
enable_updates=true
day_night_min=5000
day_night_max=15000
osmem=94M@0x0
rmem=22M@0x5E00000
ispmem=11M@0x7400000
wlandev=8189fs
wlanssid=thingino
wlanpass=thingino
```

### Wyze Cam Pan V2
```
gpio_default=18O 48i 49o 50o 51o 52o 53o 57o 59o 60o 61o 62o 63o
gpio_ir850=60
gpio_ircut=49 50
gpio_mmc_cd=48
gpio_motor_h=52 53 57 51
gpio_motor_v=59 61 62 63
motor_maxstep_h=2540
motor_maxstep_v=720
wlandev=atbm6031
wlanpass=thingino
wlanssid=thingino
day_night_min=5000
day_night_max=15000
disable_eth=true
enable_updates=true
```

### Wyze Cam V3
```
gpio_default=18O 38O 39O 47o 48o 49o 50i 51i 52o 53o 59i 62i 63o 25ID 26IDU
gpio_default_net=48o
gpio_button=51
gpio_mmc_power=48o
gpio_mmc_cd=59
gpio_wlan=57O
gpio_ircut=53 52
gpio_ir850=47
gpio_ir940=49
wlandev=8189fs
wlanssid=thingino
wlanpass=thingino
disable_eth=true
enable_updates=true
```

### Xiaomi MJSXJ03HL T31N
```
gpio_default=10O 18O 38o 39o 47I 49o 50o 51I 54O 60o 62O 63o 64i
gpio_mmc_cd=47
gpio_wlan=62O
gpio_button=51
gpio_ir850=60
gpio_ircut=49 50
day_night_min=5000
day_night_max=15000
disable_eth=true
enable_updates=true
osmem=40M@0x0
rmem=24M@0x2800000
wlandev=8189fs
wlanssid=thingino
wlanpass=thingino
```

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