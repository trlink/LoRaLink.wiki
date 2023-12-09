Welcome to the LoRaLink wiki!

I will add more stuff from time to time...

# What is LoRa-Link

Initially I created its predecessor (TR-Link) to send short messages and sensor data from inside caves. The system had some disadvantages, so I redesigned everything to build a multi user off grid communication system. The main idea was, to provide everything to stay in touch with the outside world in case of a break down of the communication systems (especially for the situation in Ukraine). 



# Build Environment

Please check the build.html file what things to use, to get the code on your ESP.


# Application Description 

This project uses Tasks, persistant tasks which are stored in a file based database and threads... It stores the data on a SD-Card. 

Even if supported in the Code, SPIFFS or LittleFS are a good choice. Initially I started with SPIFFS but ran into the problem, that files get corrupted when using fseek() and read and write in a file at a regular base. This always resulted in a damaged file. LittleFS caused more trouble than SPIFFS, so I stopped that experiment and switched directly to SD-Card, which worked out of the box and was faster then SPIFFS. SD-Cards are quite cheap and the micro SD adapter can be used as a shield...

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


