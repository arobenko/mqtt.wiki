Using CommsChampion GUI Tool as a pretend broker is very similar to the [client](https://github.com/arobenko/mqtt/wiki/Using-CommsChampion-GUI-Tool-as-Pretend-MQTT-Client). The main difference is to use "TCP/IP Server Socket" as a socket plugin.

![select plugins](https://github.com/arobenko/archive/raw/master/mqtt/wiki/broker/select_plugins.png) 

Prepare the expected broker response messages.

![expected responses](https://github.com/arobenko/archive/raw/master/mqtt/wiki/broker/response_msgs.png) 

Start your client while making sure it connects to the right TCP/IP port.

```
$> mosquitto_pub -t "hello" -m "msg" -q 2 -p 20000 -V mqttv311
```

Send the prepared outgoing messages one by one as a broker response by selecting appropriate message and clicking on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/start.png" width=20> in the "Messages to Send" area.

![send responses](https://github.com/arobenko/archive/raw/master/mqtt/wiki/broker/send_responses.png) 

All the exchanged messages should be visible in the "All Messages" area.




