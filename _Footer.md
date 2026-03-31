Hi! I have OS04D10 sensor on SigmaStar SSC377D (Uniview camera) running OpenIPC. 

I found your OS04D10 source in ingenic-sdk (4.4.94/sensor-src/t40/os04d10.c) and confirmed the init table works - chip ID 0x53/0x04/0x44 verified via I2C.

Does anyone have contact with SigmaStar SDK developers who could compile sensor_os04d10_mipi.ko for Infinity6C (kernel 5.10.61)?

The init table and all sensor parameters are ready, just need the SigmaStar sensor framework compilation.