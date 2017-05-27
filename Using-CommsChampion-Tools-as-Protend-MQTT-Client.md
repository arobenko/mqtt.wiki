Please read the general instructions on [How to Use CommsChampion Tools](https://github.com/arobenko/comms_champion/wiki/How-to-Use-CommsChampion-Tools) first.

Click on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/plugin_edit.png" width=20> to select and/or configure the plugins.

![select plugins](https://github.com/arobenko/archive/raw/master/mqtt/wiki/client/main.png)

Chose "TCP/IP Client Socket" as socket and relevant "MQTT Protocol vX" as protocol plugins. While configuring the "TCP/IP Client Socket" provide address and port of the MQTT broker. Note, that empty "Remote host" field means "localhost".

![configure plugins](https://github.com/arobenko/archive/raw/master/mqtt/wiki/client/select_plugins.png)

After plugins have been successfully applied, click the <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/add.png" width=20> button to add and configure messages to send.

![add messages](https://github.com/arobenko/archive/raw/master/mqtt/wiki/client/add_messages.png) 

Select and configure all the messages to be sent to the broker one by one. Don't forget to introduce delays between messages to allow broker to respond.

![update message](https://github.com/arobenko/archive/raw/master/mqtt/wiki/client/update_message.png) 

After all the messages have been prepared, enable reception of all the incomming messages by clicking on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/start.png" width=20>.

![start reception](https://github.com/arobenko/archive/raw/master/mqtt/wiki/client/play_received.png) 

Right after that, establish TCP/IP connection to the broker by clicking on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/connect.png" width=20>

![connect](https://github.com/arobenko/archive/raw/master/mqtt/wiki/client/connect.png) 

Right after connecting send all the messages prepared in the outgoing sequence:

![send](https://github.com/arobenko/archive/raw/master/mqtt/wiki/client/send.png) 

The "All Messages" area should display all the exchanged messages, contents of which can be easily viewed when clicked.

![analysis](https://github.com/arobenko/archive/raw/master/mqtt/wiki/client/analysis.png) 

The application can also be used to create and visualise the messages exchanged without its control. If the raw data dump is printed in some terminal, just click on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/add_raw.png" width=20> button:

![add raw](https://github.com/arobenko/archive/raw/master/mqtt/wiki/client/add_raw.png) 

and paste the raw bytes sequence in the opened window.

![add raw](https://github.com/arobenko/archive/raw/master/mqtt/wiki/client/raw_data.png)

The application will determine the message type and its contents, which will be desplayed for easy analysis. 