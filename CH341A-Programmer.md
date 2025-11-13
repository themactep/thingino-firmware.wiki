Hardware
--------

The older model CH341A, the black one with the gold edge is the most popular, the cheapest, and versatile 24/25 series EEPROM programmer.

![image](https://github.com/user-attachments/assets/ab1b6cb5-cccd-44a4-b933-a4b457d69084)

Most of these units have a nasty hardware quirk which [must be fixed](#fixing-higher-than-needed-dataline-voltage-bug) before you can use the programmer with any 3.3V flash chip.

#### CH341A programmer

[![CH341A programmer](https://img.youtube.com/vi/qXLmrmb0BJc/0.jpg)](https://youtu.be/qXLmrmb0BJc)


Software
--------

I prefer [this fork of SNANDer](https://github.com/Droid-MAX/SNANDer), but there is also

- Original [SNANDer](https://github.com/McMCCRU/SNANDer)
- [scriba](https://github.com/themactep/scriba)
- [microsnander](https://github.com/OpenIPC/microsnander) from OpenIPC
- [ch341prog](https://github.com/setarcos/ch341prog/)
- [flashrom](https://www.flashrom.org/Flashrom)


Working with a clip
-------------------

The programming clip allows you to read and write the contents of the flash memory chip without having to desolder the chip.

Connect the clip to the CH341A programmer using a DIP8 adapter and gently pinch the chip with the clip jaws. In your computer, run `snander -i` and confirm the chip is detected.

### Reading the firmware

Use `snander -r <filename>` to save a copy of the flash chip content to a file.

Repeat the procedure of reading twice back to back using different filenames. Then compare checksums of these files.

```
md5sum <filename1> <filename2>
```

If the checksums match, the firmware is saved correctly. If they don't, check your setup and repeat the process  until you get two identical files.

### Writing the firmware

Use `snander -e && snander -w <filename> -v` to erase the flash chip clean and write a new firmware to it with verification of the result.

Tutorials
---------

#### Programming Jooan A6M with a clip, part 1

[![Programming Jooan A6M with a clip, part 1](https://img.youtube.com/vi/lDzk7r3xyGE/0.jpg)](https://youtu.be/lDzk7r3xyGE)


#### Programming Jooan A6M with a clip, part 2

[![Programming Jooan A6M with a clip, part 2](https://img.youtube.com/vi/zWBrI0DF35U/0.jpg)](https://youtu.be/zWBrI0DF35U)



Troubleshooting
---------------

To make the CH341A work on a Raspberry PI, you must add these to `/boot/cmdline.txt`:

```
dwc_otg.fiq_enable=0 dwc_otg.fiq_fsm_enable=0
```

Fixing higher than needed dataline voltage bug
----------------------------------------------

Early versions, prior to version 1.7, of the cheap and popular CH341A mini programmer have a nasty bug where the voltage levels on the data lines remain at 5V even though the programmer is jumpered to 3.3V.

[@ddemos1963](https://github.com/ddemos1963) came up with an interesting hack to solve the problem in an efficient and artistic way.

![image](https://github.com/user-attachments/assets/ddcda912-a332-4c03-b932-3951328ea27e)
![image](https://github.com/user-attachments/assets/d5c94b52-d9e2-4873-aec9-e2032d77902a)

Here's what you need to do.

![image](https://github.com/user-attachments/assets/ccdbd6a6-42df-490f-ade3-c4fd74a6b882)

Sever the connection between the 5V power line and the CH341A chip. Use a sharp utility knife to cut the trace on the backside of the programmer board.

![image](https://github.com/user-attachments/assets/c370fa1e-b698-44af-a4cc-cd05857f0fbb)

Connect the 3.3V output leg of the voltage regulator to pin 9 of the CH341A IC by bridging it to a corresponding trace at the capacitor located nearby.

![image](https://github.com/user-attachments/assets/a506573c-94ff-4150-b559-2728877d3ba0)

Restore power to the chip by re-routing the 3.3V voltage from the 3v3 pin to pin 28 of the CH341A IC through the 5V pin connector on the header.

![image](https://github.com/user-attachments/assets/310e4b82-d7ac-4e03-a6fc-9222b21d6108)


***

### Update: August 2025 V1612 version from Amazon US

Some of the trace routing is slightly different, and C3 in the pictures above is now labeled C4.  I drilled out the via on the 5v trace as shown.  The rest was done as above.

<img width="1020" height="507" alt="CH341A Programmer Mod1" src="https://github.com/user-attachments/assets/26e3580c-d158-4c1a-a46c-ac069c750209" />

<img width="665" height="435" alt="CH341A Programmer Mod2" src="https://github.com/user-attachments/assets/a3a18fda-371d-4f3f-8fa4-4801f0007657" />

<img width="852" height="577" alt="CH341A Programmer Mod3" src="https://github.com/user-attachments/assets/3d90a30f-8da5-4227-af95-1b7881de9c96" />

<img width="1023" height="650" alt="CH341A Programmer Mod4" src="https://github.com/user-attachments/assets/21375633-a2d6-4a49-9880-119eb6da52e0" />



Correct orientation of clip adapter

<img width="688" height="564" alt="Screenshot 2025-08-01 134739" src="https://github.com/user-attachments/assets/c3122e87-9a87-46cf-98b0-a0f54e98e27d" />

Resources
---------

- [DIY BCQ CH341A forum](http://www.diybcq.com/thread-144131-1-1.html) (Chinese, use Chrome automatic translation)
- [CH341A Programmer](https://4pda.to/forum/index.php?showtopic=884713) (Russian, use Chrome automatic translation)
