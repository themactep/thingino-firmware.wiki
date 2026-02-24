# Installation
add `BR2_PACKAGE_GO2RTC=y` to your config to enable go2rtc compilation.

# sdcard
Alternatively, if your camera supports an sdcard, you can run [go2rtc](https://github.com/AlexxIT/go2rtc) on that via `run.sh` that runs at camera boot.

1. Format an sdcard with exfat
1. Download go2rtc for mipsel at https://github.com/AlexxIT/go2rtc/releases and extract it to the sdcard.
1. Create a file called `run.sh` and add the contents below:
```
#!/bin/sh
/mnt/mmcblk0p1/go2rtc_linux_mipsel -c /mnt/mmcblk0p1/go2rtc.yaml -d
```
4. Create a configuration file called `go2rtc.yaml` on the sdcard:
```
api:
  username: "thingino"
  password: "thingino"

streams:
  ch0:
    - rtsp://thingino:thingino@127.0.0.1/ch0#timeout=30
  ch1:
    - rtsp://thingino:thingino@127.0.0.1/ch1#timeout=30

webrtc:
  candidates:
    - stun:8555
```
5. Insert the sdcard into your camera, restart it, and navigate to port 1984 to verify that it is working.

# HomeKit
Omit setting any username and password for the api if you intend to use the HomeKit integration as it is otherwise broken right now

## Note:
** will not work on cameras with 64mb memory  
** If you are not seeing a go2rtc stream after starting, SSH to the CAM and verify the mount point in run.sh. Use vi to edit and save the file. (You will probably need to do some Google'ing to learn vi codes).