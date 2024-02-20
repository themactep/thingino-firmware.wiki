## Bootloader environment

Getting the camera up and running requires some initial setup.
Find your camera model in the list below, copy its configuration and save it as `uEnv.txt`.
Replace the `wlanssid` and `wlanpass` values with your wireless network credentials.
Copy the file to an SD card, insert the card into your camera and reboot.

### Wyze Cam V2
```
gpio_default=38o 39O 43I 46I 47o 48o 49o 51o 52o 53o 54o 57i 58i 59i 63o 64i
gpio_default_net=48o
gpio_ircut=25 26
gpio_ir850=49
gpio_mmc_cd=43 
gpio_mmc_power=48o
gpio_wlan=62O
wlandev=8189fs
wlanssid=thingino
wlanpass=thingino
disable_eth=true
enable_updates=true
day_night_min=5000
day_night_max=15000
osmem=94M@0x0
rmem=22M@0x5E00000
ispmem=11M@0x7400000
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
wlandev=8189fs
wlanssid=thingino
wlanpass=thingino
disable_eth=true
enable_updates=true
osmem=40M@0x0
rmem=24M@0x2800000
```

