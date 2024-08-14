### Video Streaming Endpoints

Thingino provides several video streaming endpoints that you can use to access your camera feeds:

**RTSP Endpoints:**
- **1080p Feed:** `rtsp://user:password@ip/ch0`
- **360p Feed:** `rtsp://user:password@ip/ch1`

You can adjust video settings by editing the configuration file located at `/etc/prudynt.conf`.

**ONVIF Support:**

Thingino also supports ONVIF for integrating with network video recorders (NVRs) and other ONVIF-compatible software.

**Default ONVIF Settings:**
- **Username:** `thingino`
- **Password:** `thingino`
- **Host:** `ip`
- **Port:** `80`

To modify the ONVIF settings, you can edit the configuration file located at `/etc/onvif.conf`.
