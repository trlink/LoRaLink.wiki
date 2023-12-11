Welcome to the LoRaLink wiki!

I will add more stuff from time to time, so feel free to come back at any time...


# What is LoRa-Link

Initially I created its predecessor (TR-Link) to send short messages and sensor data from inside caves. The system had some disadvantages, so I redesigned everything to build a multi user off grid communication system. The main idea was, to provide everything to stay in touch with the outside world in case of a break down of the communication systems (especially for the situation in Ukraine). It also can be used to send your GPS position and allows GPS tracking.

LoRa-Link supports direct 1:1 Chat and so called "Shout Out" messages which are limited in length but faster than regular chats and send to everyone (1 : many). It also supports end-to-end encryption for chat messages (only chat!). 

Through the use of SD-Cards, it's possible to host a "huge" amount of data on the micro controller, so one device can be shared among several users. The Web-Application to access the device makes it easier for clients to use the system, because only a modern browser is needed...
 

# Build Environment

Please check the build.html file what things to use, to get the code on your ESP.
During the development of this project I found some issues in used libraries. I fixed them and them them to the project owners, sometimes with (negative) response, sometime nothing happens. I forked these libraries, so make sure, that you use the forked ones if you don't want to run into troubles which are already solved...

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
- Bounce2 2.71.0
- DS3231 1.1.0
- EasyDDNS 1.8.0

Now clone the LoRaLink code (https://github.com/trlink/LoRaLink) into the Arduino-folder and open the project in the Arduino IDE. Open the tab with the file "HardwareConfig.h" and select under "hardware" the device you are using (uncomment the define, enable only one config!). 

Copy the content of the folder ".\LoRaLinkWeb\public_html" (under the LoRaLink-folder) into the root of the SD-Card and put this card into the adapter or shield.

Compile or Flash the code directly on the device. 


After flashing connect to the LoRaLinkAP Access-point and browse the Administration interface under http://192.168.5.1/administration.html



## Storage / SD-Card

The Web-Application and the user data doesn't fit on the internal memory. I also ran into problems with SPIFFS when using fseek() and regular write-operations on the file. With LittleFS I ran into problems when accessing files from different threads. A SD-Card works out of the box. You can use the supplied adapter as a shield:

![SDCard](https://github.com/trlink/LoRaLink/assets/57213091/17fdfd11-307a-443d-ad0c-839fee84ad0e)

Solder the SD-Card to the following Pins:

| Pin | T-Beam | ESP32 | Heltec ESP32v3 |
| --- | ---| ---| ---|
| VCC| 3.3v Pin | 3.3v Pin | 3.3v Pin |
| GND| Any GND Pin | Any GND Pin | Any GND Pin |
|MISO | 4 | 22 | 22 |
|MOSI | 25 | 21 | 21 |
|CS | 2 | 13 | 13 |
|SCK | 13 | 17 | 17 |




# Application Description 

This project uses Tasks, persistant tasks which are stored in a file based database and threads... It stores the data on a SD-Card.
 

Even if supported in the Code, SPIFFS or LittleFS are not a good choice. Initially I started with SPIFFS but ran into the problem, that files get corrupted when using fseek() and read and write in a file at a regular base. This always resulted in a damaged file. LittleFS caused more trouble than SPIFFS, so I stopped that experiment and switched directly to a SD-Card, which worked out of the box and was faster then SPIFFS. SD-Cards are quite cheap and the micro SD adapter can be used as a shield...

Later on, after you have a running node, the administration interface has a file uploader, so you don't need to have the SD-card accessible... 

Please also check the comments in the code, this should help a lot...



## Scheduled (persistant) Tasks

When ever the node needs to do something critical, a DB-Task will be created. Since the devices can crash anytime or get out of reach, power, or whatever the data is stored (safely) on the SD-card. In case of a reboot, the node restarts executing these tasks after connecting to the network (and after the time was synchronized). 

A task can have sub-tasks attached to it, which can execute different functions on success or failure.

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



