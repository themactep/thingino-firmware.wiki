# MQTT Integration
### MQTT Client
Thingino already has the [MQTT](https://mqtt.org/) `mosquitto_pub` and `mosquitto_sub` clients installed in the `/usr/bin` directory.
### Publishing
Publish on motion is built-in. See **Tools** > **Send to MQTT** in the web ui to set it up with your MQTT broker information.  Motion Guard must be enabled and the box for "Send to MQTT" checked.

As of May 2025, the default MQTT message {"camera_id": "020c113b8530", "timestamp": "%timestamp"} causes a publishing error.  Change your message to remove the "%timestamp" substitution.  _(Remove this line from the Wiki when corrected)._

The script that publishes on motion is `/usr/sbin/send2mqtt` which is called from the `/sbin/motion` script.

Basic syntax no password:
```
# mosquitto_pub -h host -t topic -m message
# mosquitto_pub -h 192.168.0.30 -t thingino/cam4 -m motion
```
Basic syntax with password:
```
# mosquitto_pub -h host -u username -P password -t topic -m message
# mosquitto_pub -h 192.168.0.30 -u UncleBob -P secretpassword -t thingino/cam4 -m motion
```
See full syntax:
```
# mosquitto_pub --help
```

### Subscribing

See this `mqtt_full.sh` script at [thingino-scripts](https://github.com/gtxaspec/thingino-scripts) for an example using MQTT to control a Thingino camera.

You will need to make it persistent across boots (/etc/init.d, etc/rc.local, etc).

See full syntax:
```
# mosquitto_sub --help
``` 

