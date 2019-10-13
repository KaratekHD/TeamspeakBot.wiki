## overview
The `info` command will display you a few client informations:
* Nickname
* Description
* Location - The country which the client logged on from
* Platform - The client's operating system
* Channel name - The name of the channel the client is currently in
* Channel description - The description of the channel the client is currently in
* ID - The ID of the client
* UUID - The Unique ID of the client
* Database ID - The internal ID of the client
* IP address
* ServerGroups
## usage
Again, this command doesn't need any arguments, just make sure you selected a client (see [Selecting a client with the 'select' command](https://github.com/KaratekHD/TeamspeakBot/wiki/Selecting-a-client-with-the-'select'-command) for more details).

Example:
```
botti@gamelts.nitrado.net:2 $ info
General information
Nickname: Karatek_HD
Description: 
Location: DE
Platform: Linux

Channel information
Channel name: [cspacer0]«~ Administration ~»
Channel description: 

Internal information
ID: 2
UUID: <user id>
Database ID: 80385
IP: <IP address>

ServerGroups:
ID              Name
19978           Owner
20345           Team

botti@gamelts.nitrado.net:2 $
```