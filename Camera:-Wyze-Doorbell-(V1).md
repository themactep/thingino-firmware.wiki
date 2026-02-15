# Installation Guide

The Wyze Doorbell is easy to flash with Thingino without any disassembly needed. 

## Required Materials

* Wyze Doorbell V1 (WVDB1)
* Micro USB to USB OTG Adapter
* USB-A to USB-A cable

## Initial Prep
* Remove the grey rubber cover over the micro USB port on the rear of the doorbell
* Retrieve firmware image from the [thingino supported hardware](https://thingino.com/) page . You will almost always need the second firmware option.

## Instructions

1. Setup cloner per the [setup guide](https://thingino.com/cloner)
2. If using Windows be sure to install the driver (included with cloner download)
3. Make your connections:
* One end of the USB-A cable goes into the OTG adapter, The other USB-A end goes to your computer
* The microUSB male plug on the OTG adapter plugs into the camera
* You may want to add a power adapter and plug it into the OTG Adapter for more power
4. After these connections are made, validate the cloner device shows up under dmesg in Linux or Device Manager on Windows. Under Windows make sure the driver was found, and if not, click the device and update the driver using the included files. Also refer to [this video](https://www.youtube.com/watch?v=GqStXVXOPWg) for Windows.
5. Unplug the camera temporarily. 
6. Run & configure cloner for the correct SOC (likely T31X) and firmware file using the [setup guide](https://thingino.com/cloner)
7. Click "Start" and THEN plug the micro USB on the OTG adapter back into the doorbell
8. Flashing should begin. If you receive an error, check to make sure you have chosen the correct SOC in cloner. The WVDB1 is almost always a T31X and be sure to grab the correct T31X Thingino firmware.   If the flash reaches 100% and keeps restarting flashing, wait until it gets to 100% complete and then click stop. (this is a result of having the auto restart set to True in the Cloner settings).
9. If all goes well, cloner will finish and you can click "Stop" and you should see the "THINGINO-" config wifi network appear.

