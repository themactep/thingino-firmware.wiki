### Fixing higher than needed dataline voltage bug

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
