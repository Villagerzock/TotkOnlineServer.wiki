# Packet Design

## C2S

|PacketID|Packet Name|Description|BuildUp|
|:------:|:---------:|:---------:|:-----:|
|0|PlayerJoined|Sent when a new Player Joins|`String name`|
|1|PlayerDisconnect|Sent when a Player loads a local savefile||
|2|PlayerMovement|Sends the Players Velocity(Vec3) and Rotation(Quaternion) to the Server|`float velX, float velY, float velZ, float rotX, float rotY, float rotZ, float rotW`|
|3|PlayerDamage|Sent when the Player Attacks another Player|`String playerName`|
|4|PlayerAttack|Sent when the Player Attacks a None Player Entity|`int ObjectID`|
|5|PlayerChatMessage|Exits for Testing Purposes to Send Messages from TestClients to the Servers Console|`String message`|
|6|HeartBeat|Sent from the Client to the Server for the Case of the Player being in the Inventory for longer times so that the Connection doesnt Time out||