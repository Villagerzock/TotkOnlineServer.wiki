# Packet Design

## Packet Build-up
|Type|BuildUpInBytes|
|:--:|:------------:|
|byte|just a byte|
|int|4x byte|
|String|int length, character byte array|

A Packet always consists of atleast one byte to specify the packet identification and after that the bytes for the packets data.

## C2S

|PacketID|Packet Name|Description|BuildUp|
|:------:|:---------:|:---------:|:-----:|
|0|PlayerJoined|Sent when a new Player Joins|`String name`|
|1|PlayerDisconnect|Sent when a Player loads a local savefile||
|2|PlayerMovement|Sends the Players Velocity(Vec3) and Rotation(Yaw) to the Server|`float velX, float velY, float velZ, float yaw`|
|3|PlayerDamage|Sent when the Player Attacks another Player|`String playerName`|
|4|PlayerAttack|Sent when the Player Attacks a None Player Entity|`int ObjectID`|
|5|PlayerChatMessage|Exits for Testing Purposes to Send Messages from TestClients to the Servers Console|`String message`|
|6|HeartBeat|Sent from the Client to the Server for the Case of the Player being in the Inventory for longer times so that the Connection doesnt Time out||

## S2C

|PacketID|Packet Name|Description|BuildUp|
|:------:|:---------:|:---------:|:-----:|
|0|PlayerJoined|Sent When a new Player Joins so the Client knows him|`String name, byte id`|
|1|PlayerMovement|Sends a Players Velocity(Vec3) and Rotation(Quaternion) to the Other Clients|`byte playerID(-1 if receiver should get Teleported, receivers ID if its an Anti Cheat update), float velX, float velY, float velZ, float yaw`|
|2|ServerShutdown|Sent when the Server Shutsdown|`byte reason(0 = exit,1 = error)`|
|3|HealthUpdated|Sent when the Players health points Changed|`int newHealth`|
|4|MaxHealthUpdated|Sent when the Players Max health points Changed|`int newMaxHealth`|
|5|UpdateInventory|Adds an Item to a Stash|`byte stash, int id, int amount(only sent if item is stackable,if -1 it means you have infinite, can be used for gamemodes like hidenseek)`|
|6|UpdateStashSlots|Only works for Upgradable Stashes, adds more slots to a stash|`byte stash, byte slot_amount`|
|7|PlayerKick|Sent when The Host Server wants the Player disconnected, the Server will ignore Packets from that User for the Next 10 Minutes unless Revoked by a Human|`String reason default "Kicked by the Host"`|