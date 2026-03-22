At the time of writing, there are 5 possible firmwares:

- [T31X, SC3235, SYN4343, 32MB](https://github.com/themactep/thingino-firmware/releases/latest/download/thingino-eufy_t8410x_t31x_sc3235_syn4343.bin)
- [T31X, SC3335, SYN4343, 32MB](https://github.com/themactep/thingino-firmware/releases/latest/download/thingino-eufy_t8410x_t31x_sc3335_syn4343.bin)
- [T31X, SC3336, SYN4343, 32MB](https://github.com/themactep/thingino-firmware/releases/latest/download/thingino-eufy_t8410x_t31x_sc3336_syn4343.bin)
- [T31X, SC3338, SYN4343, 32MB](https://github.com/themactep/thingino-firmware/releases/latest/download/thingino-eufy_t8410x_t31x_sc3338_syn4343.bin)
- [T31X, SC3338, ATBM6031X, 32MB, t8410c](https://github.com/themactep/thingino-firmware/releases/latest/download/thingino-eufy_t8410c_t31x_sc3338_atbm6031x.bin)

The correct one will depend on the image sensor. There is no way to know without trying each one of these. I recommend starting from last to first, assuming you bought the camera recently.

Before you do any installation of the new firmware, make sure to backup the original firmware, just in case.

## USB connection

This video shows a case that works: https://youtube.com/shorts/sRiBUtaGxl4

Requirements:
- USB-A (male) to USB-A (male) cable
- USB-A (female) to micro-usb OTG cable

Note that simple USB-A micro-usb cables won't work. There are cables that are wrongly marked and are sold on Amazon. 

### Testing the USB connection

On Windows, a driver is required. To recognize whether it works, you have to see whether Windows has an unknown driver. [The instructions to install the driver can be found here](https://github.com/themactep/thingino-firmware/wiki/Ingenic-USB-Cloner).

So Linux is easier, since you can check in `dmesg` directly without a driver.

 1. Run `sudo dmesg -w`, where `-w` will keep following.
 2. Plug in the camera
 3. A few seconds later, some messages should show up with "Ingenic" USB stuff. That means it's working.

NOTE: If `sudo dmesg -w` doesn't show anything OR the camera starts doing the mechanical rotation cycle, that means that the wire is not the correct one. It's REQUIRED to have OTG micro-usb wire, which grounds specific pins. You have to get the proper wiring to do this right.

## How to backup the camera firmware

1. DO NOT connect the camera yet
2. Ensure that the connection is possible as mentioned in the USB section above.
3. Start Ingenic Cloner with `sudo ./cloner`
4. Click on `Config`
5. Select the following options (leave everything else as is):
	1. Platform: `T`
	2. `t31x`, from the drop-down combo
	3. Board: `t31x_sfc_nor_reader_32MB.cfg`
6. Click "Save", and confirm
7. Click "Start"
8. NOW, connect the camera. It's assumed that the USB connection is correct.
9. Once the reading is done, close the cloner firmware
10. Find a directory in the form "0_Firmware_Root"
11. `cd 0_Firmware_Root`
12. Make sure each of the `.bin` files is 1 MB (exactly 1024 KB) in size
13. Run `sudo ./combine.sh`, or if you don't prefer to run this with sudo, change the permissions of the directory
14. The backup file has a name `fw_backup_full_combined.bin`

Note: Backups made via Windows cloner app are known to be corrupted (with files above 1024 KB). This backup will not be able to be restored. Please use Linux cloner app to remediate.

## Installing new firmware to the camera

To install the firmware on Eufy E220:

1. DO NOT connect the camera yet
2. Ensure that the connection is possible as mentioned in the USB section above.
3. Start Ingenic Cloner with `sudo ./cloner`
4. Click on `Config`
5. Select the following options (leave everything else as is):
	1. Platform: `T`
	2. `t31x`, from the drop-down combo
	3. Board: `t31x_sfc_nor_writer_full.cfg`
	4. Go to the POLICY tab, in the list, click on the `...`, and choose the firmware file
6. Click "Save", and confirm
7. Click "Start"
8. NOW, connect the camera. It's assumed that the USB connection is correct. It should be detected and it will start writing.
9. Wait for it to finish.
10. REMOVE THE USB CABLE IMMEDIATELY, within a few seconds, once it's finished, because it will just keep restarting

[You can now connect to the camera with wifi to configure it](https://github.com/themactep/thingino-firmware/wiki/Configuration:-Wi%E2%80%90Fi-Access).

Once you configure the camera, if the stream doesn't work, and/or the logs show some sensor error, that means you picked the wrong firmware. Try another one.