  These modules/cameras have no SD card or USB interface. They must be flashed by uart serial or tftp upload. This wiki will provide a generalized procedure to flash these cameras. For this example a Z55 aliexpress camera is flashed from an ubuntu host. Before you buy one check that it is a supported camera. This one is a 4MP T31X+GC4653 POE

 ![azz](https://github.com/user-attachments/assets/83e43681-3fd6-427a-992b-d4d20d168a3d)
 ![azd](https://github.com/user-attachments/assets/d1b06e83-e58f-4799-bdb0-6ce63ad74809)

  What you will need:
   * uart adapter, a ch340 was used-if you use a different adapter make sure it's NOT 5V
   * small cleqee clips, 24ga wire was soldered on
   * serial program,  minicom was used
   * usb data cable to the uart adapter
   * something to short the pins of the rom chip
   * the appropriate camera firmware, you should verify the download.

  Install minicom  `$ sudo apt-get install minicom`<BR>

  Connect ch340 uart connection to the camera, ch340 rx to camera tx and ch340 tx to camera rx, gnd to gnd<BR>
   *small clips are advised for the camera end, if you haven't soldered before the pads are extremely small  
   *the 3 holes under the heat sink are uart with tx being closest to the corner followed by rx and gnd<BR>
   *the ch340 is clearly labeled

   
![Screenshot from 2025-02-04 15-39-30](https://github.com/user-attachments/assets/3334ea37-5626-4ecf-bb4c-c9c9c6d2649c)

Plug the uart adapter into your computer and start minicom `sudo minicom`
ctrl-a z brings up the help menu,change the tty device to /dev/ttyUSB0 and set the upload folder to where your bin file is located everything else works as default, save as dtf? and exit menu.

Plug the camera in and you should see the camera boot on the screen if you are sucessful to this point. If the camera is not POE, make sure the ethernet cable is attached.

Uploading the firmware: the rom chip is 1/2 way under the heatsink, pins 5 and 6 are torward the middle of the board by the 4 pin audio connector (see board picture above).<BR>

  *unplug camera then plug it in and within 1 to 2 seconds short pins 5 and 6 for 2 to 3 seconds until
the camera loads into boot shell<BR>

  *Copy and paste these commands one line at a time:<BR>
isvp_t31# watchdog 0<BR>
isvp_t31# setenv baseaddr 0x82000000;<BR>
isvp_t31# setenv flashsize 0x1000000;<BR>
isvp_t31# mw.b ${baseaddr} 0xff ${flashsize}<BR>
isvp_t31# loady

At this point it should say ready to receive<BR>
Use ctrl-a z then select s choose ymodem<BR>
move down and select the bin file with the spacebar and hit enter<BR>

After about 32 minutes it should say done, hit any key to proceed<BR>

Flashing the rom: copy and paste one line at a time<BR>
sf probe 0; sf erase 0x0 ${flashsize};<BR>
sf write ${baseaddr} 0x0 ${filesize}<BR>
Then enter reset to reboot

Hopefully you have sucessfully installed thingino and you can find the camera IP on the uart display. Login to the camera with the uart connection(root/root),set your password. The Camera IP should be displayed. 




 