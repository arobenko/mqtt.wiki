
Please read the general instructions on [How to Use CommsChampion Tools](https://github.com/arobenko/comms_champion/wiki/How-to-Use-CommsChampion-Tools) first.

# Viewing Traffic Between Client and Broker

Click on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/plugin_edit.png" width=20> to select and/or configure the plugins.

![select plugins](https://github.com/arobenko/archive/raw/master/mqtt/wiki/proxy/1.png)

Chose "TCP/IP Proxy Socket" as socket and relevant "MQTT Protocol vX" as protocol plugins. While configuring the "TCP/IP Proxy Socket" provide local port for clients to connect to and original MQTT server address and port in "Remote X" fields. Note, that empty "Remote host" field means "localhost".

![select plugins](https://github.com/arobenko/archive/raw/master/mqtt/wiki/proxy/2.png)

Save your configuration as **default.cfg** file to force next start of the [CommsChampion Tools](https://github.com/arobenko/comms_champion#commschampion-tools) to use them right away without need to constantly reconfigure.

After applying the plugins, click on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/start.png" width=20> to allow reception of incoming messages.

![select plugins](https://github.com/arobenko/archive/raw/master/mqtt/wiki/proxy/3.png)

Now, connect your MQTT client to the local port of the opened "proxy socket" (20000 in the example above).

```
$> mosquitto_pub -t "some/topic" -m "some_message" -q 2 -p 20000 -V mqttv311
```

All the exchanged messages should be successfully displayed and available for visual analysis.

![select plugins](https://github.com/arobenko/archive/raw/master/mqtt/wiki/proxy/4.png)



