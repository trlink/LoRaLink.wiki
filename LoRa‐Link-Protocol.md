# Protocols 

LoRa-Link uses 2 different protocols:

- Network (aka SkyNet)
- Application (aka LoRa-Link)

Supported Transport can be TCP and LoRa.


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
|Sender ID    | DWORD| 4    | Sender Device ID|
|Receiver ID  | DWORD| 4    | Receiver Device ID|
|Origin ID    | DWORD| 4    | Originating Device ID|
|Via ID       | DWORD| 4    | Via Device ID|
|Data         | BYTE | XX   | Data|
|CheckSum     | DWORD |4    | CheckSum of complete message|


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

When the sender sends a timestamp, the receiving node uses it, to set its local if if it has no other source. Only when the node has a synchronized time, it will start the DB Task schedule and execute its tasks...

If the message is a directed message, the message will be forwarded, if the receiving node is the responsible forwarding node (Via Node). If the device is the receiver (or if the message used 0 as receiver ID) it will answer the message with a HELLO_CONF.

When the message is not directly for the receiving node, it will be ignored, when the sender is in the node- and routing-table, otherwise a HELLO_REQ will be send to the sending node.  


#### HELLO_REQ

This command will be send, if the sender does not know anything about the receiving node. The retrieved information will be used for the interface to show the device name or device location or to change the importance of the node in the routing.


#### HELLO_CONF

This command will set the device state to "connected". 


#### QUERY_REQ

If a node doesn't know a node ID or the name of the device, or if the routing information missing,  
 


## LoRa-Link

This protocol is on the application layer. It is responsible to send the Chat- or ShoutOut-Messages to the recipient. It is also responsible to send the GPS tracking information.

### Message Structure (Header)

Every message contains the following data:

|Name         | Type | Size | Desc |
| --- |---|---|---|
|Protocol Type |BYTE  |1     |Type of message / command|
|Sender Device |DWORD |4    | ID of the sending node|
|User ID       |DWORD |4     |ID of the sending User|
|Payload Len   |BYTE | 1    | Length of the payload data|
|Data         |      | xx||

### Message Type / Command

| Command | Description |
| --- | --- |
| DATA_HEADER | This command informs the receiver about a file which is stored on the sender device |
 