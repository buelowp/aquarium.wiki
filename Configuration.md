# Aquarium runtime configuration

The application reads a file in $HOME/.config when it starts up to tell it how to find all of the pins it needs, and to enable or disable specific features. The order in the file isn't relevant, and if a value isn't present, it is ignored and a sensible default is applied.

## Adafruit IO Connection
```
adafruitio_port = 8883;
adafruitio_server = "io.adafruit.com";
adafruitio_user_name = "";
adafruitio_key = "";
enable_adafruitio = 0;
```

* **adafruitio_port** is the AdaIO MQTT port number. Best choice is 8883, but 1883 works as well, it's just not secure.
* **adafruitio_server** is the server name to connect to, default will work for now
* **adafruitio_user_name** is the username you use to connect to the service with
* **adafruitio_key** is the secret key for the connection
* **enable_adafruitio** is a 0 if disabled, 1 if enabled.

## Local MQTT connection
```
local_mqtt_port = 1883;
mqtt_server = "mqttserver";
mqtt_user_name = "";
mqtt_password = "";
mqtt_name = "";
enable_mqtt = 0;
```

* **local_mqtt_port** MQTT server port to connect to
* **mqtt_server** Server name or IP to connect to
* **mqtt_user_name** Add a username if your MQTT connection requires this
* **mqtt_password** Add a password if your MQTT connection requires this
* **mqtt_name** This is the MQTT identifier that will be broadcast to both the MQTT server and the AdaIO server. If this is not set, the default is to try to obtain the local host name, and if that doesn't work, it defaults to aquarium.
* **enable_mqtt** Enable or disable MQTT, 0 if disabled, 1 to enable it

onewire_device = "10-xxx";

flowrate_pin = 0;
onewire_pin = 19;
debug = "INFO";


enable_flowrate = 0;
red_led = 15;
yellow_led = 16;
green_led = 17;
pump_pin = 11;
o2sensor_address = 0x61;
phsensor_address = 0x63;
spi_device = "/dev/spidev0.0";
water_level_channel = 0;