# MQTT Integration
### MQTT Client
Thingino already has the [MQTT](https://mqtt.org/) _mosquitto_pub_ and _mosquitto_sub_ clients installed in the /usr/bin directory.
### Publishing
Publish on motion is built-in. See **Tools** > **Send to MQTT** in the web ui to set it up with your MQTT broker information.  Motion Guard must be enabled and the box for "Send to MQTT" checked.

As of May 2025, the default MQTT message {"camera_id": "020c113b8530", "timestamp": "%timestamp"} causes a publishing error.  Change your message to remove the "%timestamp" substitution.  _(Remove this line from the Wiki when corrected)._

The script that publishes on motion is _/usr/sbin/send2mqtt_ which is called from the _/sbin/motion_ script.

### Subscribing

See this _**mqtt_full.sh**_ script at [thingino-scripts](https://github.com/gtxaspec/thingino-scripts) for an example using MQTT to control a Thingino camera.

You will need to make it persistent across boots (/etc/init.d, etc/rc.local, etc).
 

