Welcome to the LoRaLink wiki!

I will add more stuff from time to time, so feel free to come back at any time...


# What is LoRa-Link

Initially I created its predecessor (TR-Link) to send short messages and sensor data from inside caves. The system had some disadvantages, so I redesigned everything to build a multi user off grid communication system. The main idea was, to provide everything to stay in touch with the outside world in case of a break down of the communication systems (especially for the situation in Ukraine, or in the Ahrtal in Germany). It also can be used to send your GPS position and allows GPS tracking (and export to GPX).

![1000055603](https://github.com/trlink/LoRaLink/assets/57213091/cdbf3c06-ebdf-4e92-b95a-e9872757e279)


LoRa-Link supports direct 1:1 Chat and so called "Shout Out" messages which are limited in length but faster than regular chats and send to everyone (1 : many). It also supports end-to-end encryption for chat messages (only chat!). 

Through the use of SD-Cards, it's possible to store a "huge" amount of data on the micro controller, so one device can be shared among several users. The Web-Application to access the device, makes it easier for clients to use the system, because only a modern browser is needed...

## GPS Tracking

With the latest version LoRa-Link uses leaflet & openstreetmap data to show the position of the nodes on a map. The downloaded map tiles are stored on the SD-card for later use, when the device is offline:

![1000058193](https://github.com/trlink/LoRaLink/assets/57213091/2c02733d-8fb5-4f50-be81-f61e56943c5c)

For automatic tile downloading, you need to connect the device to a WiFi-Network, open the device with the wifi assigned IP, open the map and browse the location where you are interested in (also in the wanted zoom level). Tiles which where visited will be sent automatically to the device if they don't exist. Since resources are very limited, only one tile will be uploaded at the same time, so this will take some time...

It is also possible to record GPS tracks (interval 3min) and export them as GPX-files.

## POI Management

You can create POI's which will be shown on the Map. You can export and import your POI's.

![poismgmt](https://github.com/trlink/LoRaLink/assets/57213091/574d8bd9-7c47-41c0-92cd-a2c04d9464ab)

## Route planning

You can use the measurement-tool to measure distances between two or more points. After enabling measurement, you can right click to end measuring, or press "X" at the end label:

![newui](https://github.com/trlink/LoRaLink/assets/57213091/c39b0595-d6c8-4e3e-ac9c-74873717f85b)

## Packet Radio over LoRa

Even if LoRa-Link is a complete multi user messaging device, it supports the Packet Radio protocol. You can change the device's mode to Packet Radio via the user button. You can use flexnet or any Packet Radio software which supports serial connections (KISS) over USB:

![Paxon](https://github.com/trlink/LoRaLink/assets/57213091/23a2fb27-9242-43cf-b7f6-3efd55515d51)


# How it works

When you are placing nodes around your area, they automatically connect to each other and create a (mesh) network. Messages travel across the entire network following the shortest known path to reach any node in the network. You don't need to configure routes or paths to create or extend your / the  network.

![Network](https://github.com/trlink/LoRaLink/assets/57213091/96651f56-6337-482a-8aa2-f6cb3a95dfd6)

If a path is "blocked" or non existent anymore, the nodes choose another path (if possible). If a node fails, you can replace it by any other node. The new node will take
![flexnet](https://github.com/trlink/LoRaLink/assets/57213091/b44e6cb5-5b4b-486b-9f91-1021330d2e10)
 over routing the packets without configuration (if it was not serving as a public repeater, if it was a public repeater and when the data was lost, all users are gone, if the content on the sd-card was not backed up).

## Range of a node

As always, when we are talking about radio communication: it depends on:

* LOS (Line of sight, yes / no)
* Antenna, Antenna, Antenna...
* Height above ground
* Output power (to be fair)
* QRN / QRM (Noise, nature (Sun eruption, ...) or Men made (other signals on the same frequency)
* LoRa Settings

If everything is perfect, there are distances covered reaching 200km. In my urban environment (indoor receiver, small rubber antenna) I get around 200m. I already reached 700m from a small mountain (Tetraeder, Bottrop, Germany) to another hill, where I had to hide one node near the ground with a short antenna, that it not got found...



### LOS - Line of sight

The higher a frequency, the more influence buildings or other objects have between two receivers: the attenuation of an object between two receivers is greater at 800Mhz than at 433Mhz. Line of sight means that there are no objects between the receiver. 

### Antenna

The most important part on a radio: If the antenna is rubbish, the most expensive radio can't produce good results. But a cheap radio can work perfectly on a good antenna. When I lived in Austria, 15 years ago, I wasn't able to reach the most popular relais at the Gerlitze (2m) with my small antenna. Then somebody gave me an old TV Yagi antenna, matched to 2m ham radio and from that day on, I was able to reach the relais in a distance of 50km. But such directional antennas have the disadvantage, that they only work in one direction...

So if you are not planning to build a link between 2 nodes, yagi antennas aren't a good choice. A bettter choice is a ground plane antenna, which works in all directions. You can cheaply build them by your own, if you have a VNA at hand (will add instructions here later).

### Height above ground

Yes, the ground also have some influence on the performance of an antenna, so when you can, place your antenna as height as you can...

### Output power

Yes, it also have influence on the distance your signal can be heard. But to be honest: instead increasing the power, use a better antenna!


### LoRa Settings

The settings have a significant influence on the distance of your signal: If you reduce the bandwidth, the signal can be heard in a greater distance. Reducing the bandwidth by half is like increasing the output power by 4!

# Build Environment

Please check the build.html file what things to use, to get the code on your ESP (For the moment, the Wiki is more recent).
During the development of this project I found some issues in used libraries. I fixed them and send them to the project owners, sometimes with (negative) response ("depends on architecture"), sometime nothing happens (last change 4 years ago). I forked these libraries, so please make sure, that you use the forked ones if you don't want to run into troubles (crashes) which are already solved...

## Arduino IDE

Download the Arduino IDE and add the following URL to the Board-Manager: 

https://espressif.github.io/arduino-esp32/package_esp32_index.json

After installing the ESP-Toolchain go to your Home-Directory open the "Arduino" folder, which should have a sub directory named "libraries". Go into this folder and clone the following repositories:

- https://github.com/trlink/SX12XX-LoRa
- https://github.com/trlink/WSFFileDB
- https://github.com/trlink/ESP32_HTTPS_Server
- https://github.com/trlink/TinyGPS

Now install the following libraries from the Arduino IDE:

- NTPClient 3.2.1
- SD 1.2.4
- Adafruit SSD1306 2.5.7
- ArduinoJson 6.19.4
- DS3231 1.1.0
- EasyDDNS 1.8.0

(Updated versions may be ok too, but you need to check it by yourself)

Now clone the LoRaLink code (https://github.com/trlink/LoRaLink) into the Arduino-folder and open the project in the Arduino IDE. Open the tab with the file "HardwareConfig.h" and select under "hardware" the device you are using (uncomment the define, enable only one config!). Set the controller in the Arduino IDE too...

Copy the content of the folder ".\LoRaLinkWeb\public_html" (under the LoRaLink-folder) into the root of the SD-Card and put this card into the adapter or shield.

If they don't exist, create the following folders:

* tiles
* tiles_sat
* config
* data
* poidata



Compile or Flash the code directly on the device. 

If you want to change the web application, you can use Apache Netbeans to open the project.


After flashing, connect to the LoRaLinkAP Access-point and browse the Administration interface under http://192.168.5.1/administration.html

![1000055597](https://github.com/trlink/LoRaLink/assets/57213091/cfa2fad3-cfb7-4382-afe9-a81fd479c103)


## Storage / SD-Card

The Web-Application and the user data doesn't fit in the internal memory. I also ran into problems with SPIFFS when using fseek() and regular write-operations on the file. With LittleFS I ran into problems when accessing files from different threads. A SD-Card works out of the box. You can use the supplied adapter as a shield:

![SDCard](https://github.com/trlink/LoRaLink/assets/57213091/17fdfd11-307a-443d-ad0c-839fee84ad0e)

Solder the SD-Card to the following Pins:

| Pin | T-Beam | ESP32 | Heltec ESP32v3 |
| --- | ---| ---| ---|
| VCC| 3.3v Pin | 3.3v Pin | 3.3v Pin |
| GND| Any GND Pin | Any GND Pin | Any GND Pin |
|MISO | 4 | 22 | 7 |
|MOSI | 25 | 21 | 6 |
|CS | 2 | 13 | 4 |
|SCK | 13 | 17 | 5 |




# Internal Application Description / Workflows 

This project uses Tasks, persistant tasks which are stored in a file based database and threads... It stores the data on a SD-Card.
 
Even if supported in the Code, SPIFFS or LittleFS are not a good choice. Initially I started with SPIFFS but ran into the problem, that files get corrupted when using fseek() and read() and write() in a file at a regular base. This always resulted in a damaged file or data loss. LittleFS caused more trouble than SPIFFS, so I stopped that experiment and switched directly to a SD-Card, which worked out of the box and was faster then SPIFFS. SD-Cards are quite cheap and the micro SD adapter can be used as a shield (to make it short: yes, they are mandatory ;) )...

Later on, after you have a running node, the administration interface provides a file upload to update the files on the card, so you don't need to have the SD-card accessible... 

If you plan to modify the code, please also check the comments in the code, this should help a lot...




## Scheduled (persistant) Tasks

When ever the node needs to do something critical, a DB-Task will be created. Since the devices can crash anytime or get out of reach, power, or whatever the data is stored (safely) on the SD-card. In case of a reboot, the node restarts executing these tasks after connecting to the network (and after the time was synchronized). 

A task can have sub-tasks attached to it, which can execute different functions on success or failure. The task scheduler checks every 20 seconds if there are tasks which needs to be executed. 

| Task name | Description |
| --- | --- |
| QUERYNODE | This task will be created, if a node does not know how to contact a specific node. It will ask in the local sphere if the node is known, if true, another node answers with the missing data, so that the node can reach the node and query for the data. |
| QUERYUSER | If an user sends a message to another user on another device, the user will be queried on the other device |
| SENDMESSAGE | This task sends the Data Header to the receiver node. |
| RSTFILETRANSFER | This task restarts data / message transfers which my be interrupted due to an unreachable device |  
| REQUESTFILEDATA | This task will be created, when the data header was recieved, to retrieve the data from the sender node |
| CONFIRMTRANSFER | Created with the data header, released and activated when all data blocks where retrieved |
| CHECKWEBSERVER | Task which resets the ESP when the web server is not longer reachable. |
| SEND_POSITION | Task which sends the actual GPS position via LoRa |


### QUERYNODE 

When a user starts a chat to another user, the user id and the node id of the remote device must be known by the sending node. In this case user1@node3 is unknown to the sending node, so it creates a task to query "node3" and a task to query for the user ID of "user1" (QUERYUSER). The task are linked together, so when QUERYNODE is finished, QUERYUSER will be started (or removed, depends on the result).

QUERYNODE happens on SkyNet-Protocol level and will send a "QUERY_REQ" to all local connections (in the first try). The outcome of QUERY_REQ is a HELLO_REQ / HELLO_IND when a node sends information to the requesting node (happens on SkyNet-Level). When the request was answered, the device should have the node in the node-table, and will release the "QUERYUSER"-Task (or remove it, when the task failed).  

### QUERYUSER

When a chat-command was send to the device via the web-application, the device lookup the ID of the requested user in the users contact-table. If the user is known, only a SENDMESSAGE-task will be created, otherwise QUERYUSER (and maybe QUERYNODE) and chained together. When the node is known on the device, the USERQ_REQ will be send to the other node (this happens on LoRaLink-Protocol level). When the answer was received, the SENDMESSAGE-Task will be released (or removed, depends on the answer).

### SENDMESSAGE

When a chat-command was send to the device via the web-application, this task sends the data-header to the receiver node and informs it about the pending data transfer. This task will be removed, after the header was confirmed by the other device (the data flow changes, the device is not sending the data, the device waits until the data is fetched).

### REQUESTFILEDATA 

This task will be created, when the data header was recieved, to retrieve the data from the sender node. If the device restarts, crashes or lost connection, this task will ensure, that the data will be retrieved. After the last block was received, the CONFIRMTRANSFER-Task will be enabled to free ressources.

### CONFIRMTRANSFER 

This task will send the DATA_COMPLETE_IND to the other device. After the message was confirmed, on the sender side the data will be removed from the data-tables and on the receiver side the message will be marked as transferred (and removed from the data tables).

### CHECKWEBSERVER 

This task checks if the internal web server can be connected. After 3 failures, the device restarts. Before I fixed a bug in the used web server library, the webserver often crashed or got unresponsive and also crashed the WiFi-Network.


### SEND_POSITION 

If one of the users enabled sending the position, this task sends the position every 15 seconds. This task will be removed when the user disables position tranmission.



# Licensing

The code is free to use for personal use, if unmodified. If you want to use the project commercially, you have to obtain permission! It's not allowed to use this code inside of ruzzia and states supporting ruzzia!