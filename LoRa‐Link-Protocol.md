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


## LoRa-Link

This protocol is on the application layer. It is responsible to send the Chat- or ShoutOut-Messages to the recipient. It is also responsible to send the GPS tracking information.

### Message Structure (Header)

Every message contains the following data:

|Name         | Type | Size | Desc |
| --- |---|---|---|
|Protocol Type |BYTE  |1     |Type of message / command|
|Sender Device vDWORD |4    | ID of the sending node|
|User ID       |DWORD |4     |ID of the sending User|
|Payload Len   |BYTE | 1    | Length of the payload data|
|Data         |      | xx||

### Message Type / Command

| Command | Description |
| --- | --- |
| DATA_HEADER | This command informs the receiver about a file which is stored on the sender device |
 