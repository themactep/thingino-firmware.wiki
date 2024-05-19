## With Cloner over USB

If your camera has a USB port there is a good chance you can reflash it using Ingenic USB Cloner Tool.
Follow the instruction at https://thingino.com/cloner/

## From U-Boot shell

Download full firmware image and save it on an SD card:
```
wget https://github.com/themactep/thingino-firmware/releases/download/firmware/thingino-wyze_c3_t31x_rtl.bin
mv thingino-wyze_c3_t31x_rtl.bin /mnt/sdc1/fw.bin
```

Login into U-Boot shell and run:
```
setenv baseaddr 0x82000000; setenv flashsize 0x1000000;
mw.b ${baseaddr} 0xff ${flashsize}; fatload mmc 0:1 ${baseaddr} fw.bin;
sf probe 0; sf erase 0x0 ${flashsize};
sf write ${baseaddr} 0x0 ${filesize};
reset
```