## basic console commands
I am going to introduce the basic commands for the bot's console.
### Broadcast a message to the server
Try the following:
```
say Hello World!
```
The output should look like this:
```
botti@gamelts.nitrado.net:~ $ say Hello World!
[11:16:26] Broadcasted ' Hello World!'
botti@gamelts.nitrado.net:~ $
```
![Screenshot](https://i.imgur.com/yWb4jjC.png)

### listing all online clients
Try `ls`:
```
botti@gamelts.nitrado.net:~ $ ls
The following Users are online: 

ID      Nickname
2       Karatek_HD

Total: 1
botti@gamelts.nitrado.net:~ $
```
### displaying user informations
First of all, you'll have to select a user. In this example, I am going to select 'Karatek_HD' with the ID 2.
```
botti@gamelts.nitrado.net:~ $ select 2
You selected Karatek_HD.
botti@gamelts.nitrado.net:2 $
```
Now, you can fire up the `info` command:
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
### quitting the bot
For ending the bot, you can use the `exit` command and a few aliases:
```
botti@gamelts.nitrado.net:2 $ exit
[11:24:47] Shutting down.
```
### the 'help' command
Try `help` for a list of available commands:
```
botti@gamelts.nitrado.net:2 $ help
List of commands:
'exit' - End this bot
'say <text>' - Send a message to the server.
'ls' - list all clients
'select <id> - select a client
'info' - get information about a client, use 'select' first!
'kick' (<message>) - kicks a client with an optional message, use 'select' first!
'sgroups' - get a list of all server groups
'cgroups' - get a list of all channel groups
'addsgroup <group id>' - add a client to a server group, use 'select' first!
'delsgroup <group id>' - remove a client from a server group, use 'select' first!
'about' - get version informations
'license' - get license informations'help' - See this list
botti@gamelts.nitrado.net:2 $ 
```
For more commands and explanations, see the 'command reference'!