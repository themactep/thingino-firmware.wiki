Thingino by default doesn't support SSL/TLS due to resource constraints in cameras. This tutorial shows how to support SSL/TLS by building thingino yourself from source, which is made very easy to do, thanks to the way it works. A reverse proxy can be used (stunnel) for the main Web UI that controls the camera settings, to protect from eavesdropping your root password. 

Note that using Wireguard is a much better option. If you can restrict access to your camera Web UI to Wireguard interface or 127.0.0.1/localhost (we'll show in this tutorial how to do it) and then use an SSH tunnel to access your camera, that's a much better and convenient (and equally secure) option that works with the default software.

### Before you start:

1. Make sure you know how to build thingino and deploy it to your camera (this can be done remotely, very convenient, but you need to know how to use build tools). Refer to [this tutorial](https://github.com/themactep/thingino-firmware/wiki/Building-from-sources). We assume here that you know how to build and do OTA deploys. Please practice this before starting to mess with new builds with more complex things, like SSL/TLS.

2. Prepare your SSL/TLS certificates, whether with a self-signed CA (certificate authority) or not. You have to have good knowledge about this topic. This tutorial assumes that you understand how this works.

WARNING: DO NOT use heavy protocols like RSA-4096. Maybe RSA-2048. Cameras cannot really handle too much processing. At least this is the author's observation.

3. Before blocking http access


### How to add the SSL/TLS encryption to Thingino build:

1. In your source build dir, find the file `local.fragment` and add the line `BR2_PACKAGE_STUNNEL=y` to . This adds stunnel software to the build, a software that can act as a reverse proxy and that will be the main tool for SSL/TLS.
2. Compile the camera firmware.
3. Push the firmware to the camera


