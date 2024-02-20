## Bootloader environment

Getting the camera up and running requires some initial setup.
Find your camera model in the list below, copy its configuration and save it as `uEnv.txt`.
Replace the `wlanssid` and `wlanpass` values with your wireless network credentials.
Copy the file to an SD card, insert the card into your camera and reboot.

### Cinnado D1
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
wlandev=atbm603x_wifi_sdio
wlanssid=thingino
wlanpass=thingino
```

### Wyze Cam V2
```
gpio_default=38o 39O 43I 46I 47o 48o 49o 51o 52o 53o 54o 57i 58i 59i 63o 64i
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

### Xiaomi MJSXJ03HL T31N
```
gpio_default=10O 38o 39o 47I 49o 50o 51I 54O 60o 62O 63o 64i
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

