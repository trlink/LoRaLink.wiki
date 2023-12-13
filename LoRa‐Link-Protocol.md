# Protocols 

LoRa-Link uses 2 different protocols:

- Network (aka SkyNet)
- Application (aka LoRa-Link)

Supported Transport can be TCP and LoRa and the maximum allowed packet size is 250 (SKYNET_PROTO_MAX_PACKET_LEN) bytes.


## SkyNet
 
Yes i know, but I wanted it so... :)

SkyNet is responsible for building the net, connect to nodes and forwards data through the net.




### Message Structure (Header)

Every message contains the following data:

| Name | Type | Size | Desc |
| --- | --- | --- | --- |
|Msg Length   | BYTE | 1    | Overall Length of message|
|Msg ID       | DWORD| 4    | ID of Message from sender|
|Msg Type     | BYTE | 1    | Type of Message (COMMAND & SUB_COMMAND)|
|Hop Count    | DWORD| 4    | Number of Hops passed|
|Sender ID    | DWORD| 4    | Sender Device ID*|
|Receiver ID  | DWORD| 4    | Receiver Device ID*|
|Origin ID    | DWORD| 4    | Originating Device ID*|
|Via ID       | DWORD| 4    | Via Device ID*|
|Data         | BYTE | XX   | Data|
|CheckSum     | DWORD |4    | CheckSum of complete message|

* Device ID = Node ID i was not consistent here... :(


### Message Type / Command

The message type consists out of a command and a sub command. Sub commands are IND(dication), CONF(irmation), REQ(uest) and RESP(onse). Requests are send, if something will be required, a REQ will be answered with a RESP. Indications are sent, when the sender side wants to inform the recieving side about something. A IND will be answered with a Confirmation.

| Command | Sub Command | Description |
| --- | --- | --- |
| HELLO | IND | Used to connect to the network. A receiver picks up the message and sends a HELLO_CONF. The HELLO_IND also contains time information to synchronize the time between the different nodes |
| HELLO | CONF | The answer to a HELLO_IND. When this message is received, the device changes its state to connected | 
| HELLO | REQ | When a device receives a message for a unknown device, it sends a HELLO_REQ to the unknown device to retrieve the device info |
| KEEPALIVE| IND | The device sends this message to keep other devices informed that the device is still available |
| QUERY| REQ | When a device is unknown and the node does not know how to reach the device, it sends a QUERY_REQ to the network. The device which knows the Node answers with a QUERY_RESP. The Node can than build its routing table and send the HELLO_REQ to the unknown Node. |
| QUERY| RESP | The answer on a QUERY_REQ |
| DATA | IND | Incoming LoRa-Link protocol data |
| DATA | CONF| The answer |
| PROTOCOL_MSG | CONF | Answer to a message, if the recipient can't be reached | 


#### HELLO_IND

This command will be send in regular intervals, as long as the node is not connected. The messages contains the following payload:

| Name| Size | Description |
| --- | --- | --- | 
| Device Type | 1 | Type of the device, can be set in the configuration. Informs the receiver if it is a repeater or personal device. The type has some influence on the routing |
| Length Name | 1 | Length of the device name |
| Device Name | x | Name of the sending node |
| Latitude | 4 | Configured position of the Node |
| Longitude | 4 | Configured position of the Node |
| Orientation | 1 | Coordinate system orientation (deprecated) |
| Timestamp | 4 | Current time on the node (if the node has a time source like RTC, GPS or NTP) |

When this command is received, the node checks, if the sender is already in the node table, if not it will be added. If the node is not inside the routing table, it will be added there too...

When the sender sends a timestamp, the receiving node uses it, to set its local time, if it has no other source like GPS, RTC or NTP. Only when the node has a synchronized time, it will start the DB Task scheduler and execute its tasks...

If the message is a directed message, the message will be forwarded, if the receiving node is the responsible forwarding node (Via Node). If the device is the receiver (or if the message used 0 as receiver ID) it will answer the message with a HELLO_CONF.

When the message is not directly for the receiving node, it will be ignored, when the sender is in the node- and routing-table, otherwise a HELLO_REQ will be send to the sending node.  


#### HELLO_REQ

This command will be send, if the sender does not know anything about the receiving node. The retrieved information will be used for the interface to show the device name or device location or to change the importance of the node in the routing. We don't answer this REQ by a RESP, since the receiver will send a HELLO_IND...


#### HELLO_CONF

This command will set the device state to "connected" when received. 


#### KEEPALIVE_IND

This message will be sent when there where 5min of inactivity on the RX side. The message will not be answered if received to reduce the transmission count. This message will reset an internal timer on all receiving devices. If the sender was not inside the routing table or is not known in the node table a HELLO_REQ will be send to the sender device.

This message has no payload.


#### QUERY_REQ

If a node doesn't know a node ID or the name of the device, or if the routing information missing, it creates a DB-Task (DBTASK_QUERYNODE) to retrieve the information from any node who received the request. If no answer was received, a flag will be set, that allows the receiving nodes to forward the request to other known nodes. 

Every message contains the following data (payload):

|Name         | Type | Size | Desc |
| --- |---|---|---|
| Allow Forward | byte | 1 | If set to 1, the message can be forwarded to other devices, if the receiving node can't answer the request |
| Length of Name | byte | 1 | Length of the node name |
| Name  | byte | xx | Name of the Node to query (can be empty) |
| Node ID | DWORD | 4 | ID of the Node to query (can be 0) |
| Schedule ID | DWORD | 4 | ID of the Schedule which created the request, it will be sent back with the RESP to remove the task |

When this message was received,  the device (node) checks if the Node ID is set und try to find the ID in it's node table, if the node can't be found by the ID, the name will be used. If the name or the ID was found a query response will be send.



#### QUERY_RESP

This message will be send, when a QUERY_REQ was received and if the receiver knows the requested node.

Every message contains the following data (payload):

|Name         | Type | Size | Desc |
| --- |---|---|---|
| Length of Name | byte | 1 | Length of the node name |
| Name  | byte | xx | Name of the Node to query (can be empty) |
| Node ID | DWORD | 4 | ID of the Node to query (can be 0) |
| Schedule ID | DWORD | 4 | ID of the Schedule which created the request, it will be sent back with the RESP to remove the task |
| Device Type | int | 2 | Type of device (repeater, personal node, ...)|

If the message was send through the DB-Task Scheduler (Schedule ID > 0), the Schedule will be removed.


### Routing

![MsgFlow](https://github.com/trlink/LoRaLink/assets/57213091/d79b850c-a7f3-4cfb-82ec-583592b70b57)

Messages are handled inside a CSkyNetConnectionHandler. The connection handler has a source type (LoRa-Modem or TCP connection). Together with its TaskID the connection from which a message was received is identifiable.

The node table (struct) in CSkyNetRouting.h uses the following information:

* Node ID
* Via Node ID
* Hop Count
* Node Type

The Node ID is the receiver node of a message. The Via Node ID is the first node in the chain, from which the Node ID can be reached. The Hop Count specifies the number of nodes inside the chain to reach the node. The node type defines how reliable a path is:

The Node Type will be set in the Administration Interface and can be:

* Personal (Your own device, the device location can change any time)
* Resonal Repeater (Your own device, shared with other users (maybe a device per family), the location can change any time)
* Repeater with public access (The device location is fixed and the device accept user registrations)
* Repeater (The device location is fixed, registrations are forbidden)

When searching for a route to a specific device the function SearchBestMatchingRoute() searches for repeater with a fixed location first and uses the path with the lowest hop count. If it can't find a repeater, it searches inside the personal devices and choose the device with the lowest hop count.

If a connection was closed (in case of IP disconnect or in case of LoRa idle timeout), the node and all nodes where the node (or TaskID) is the transport node will be removed from the routing table. When a message was received the device checks, if the sender is in the routing table, if not it will be added.  



## LoRa-Link

This protocol is on the application layer. It is responsible to send the Chat- or ShoutOut-Messages to the recipient. It is also responsible to send the GPS tracking information. This protocol is send inside a SkyNet DATA_IND message.

### Message Structure (Header)

Every message contains the following data (payload):

|Name         | Type | Size | Desc |
| --- |---|---|---|
|Protocol Type |BYTE  |1     |Type of message / command|
|Sender Device |DWORD |4    | ID of the sending node|
|User ID       |DWORD |4     |ID of the sending User (can be 0)|
|Payload Len   |BYTE | 1    | Length of the payload data|
|Data         |      | xx||

### Message Type / Command

| Command | Description |
| --- | --- |
| DATA_HEADER | This command informs the receiver about a file which is stored on the sender device |
| DATA_HEADER_RESP | The answer on a DATA_HEADER |
| DATA_REQ | This command will be used to request a specific block from a message |
| DATA_RESP | This command will be used to request a specific block from a message |
| DATA_COMPLETE_IND | This command will be send, if the receiver node of a message has received the whole message |
| DATA_COMPLETE_RESP | The answer to the IND |
| USERQ_REQ | If the device does not know the receiver user ID of a message |
| USERQ_RESP | The answer on a User Query |
| SHOUTOUT_IND | Incoming ShoutOut |
| SHOUTOUT_CONF | Answer |

#### DATA_HEADER

The DATA_HEADER message informs the receiver about a message. The device will prepare the message in the database (nDataHeaderTableDef and nDataTableDef). Since the data have to be send in blocks, the necessary number of blocks are reserved in the DataTable (1 : n). After the data was written, two tasks are created:

* DBTASK_CONFIRMTRANSFER
* DBTASK_REQUESTFILEDATA

With the header the data flow direction changes and the node starts to request block by block until all blocks are received. When all blocks are received, the 2nd task will be started to confirm the transfer. This task make sure, that the data tables get cleaned after transfer (check Task description).

After creating the tasks, the RESP will be send. 

This message will be send by the DB Task Scheduler (DBTASK_SENDMESSAGE), when a user send a chat message via the web application.


 
#### DATA_HEADER_RESP

When this message was received, the device removes the DBTASK_SENDMESSAGE, which was created from the Web-Application.




 