## overview
This command will kick a selected client.
## usage
The command can be used in two ways:
```
kick
```
will kick the client without a message and
```
kick <message>
```
with a message.

Example:
```
botti@gamelts.nitrado.net:3 $ kick
[12:07:49] Client Karatek_HD was kicked
[12:07:49] Client 3 logged out!
botti@gamelts.nitrado.net:3 $
```
![Screenshot 1](https://i.imgur.com/iHy7q6a.png)

Kicking with a message is a bit buggy:
```
botti@gamelts.nitrado.net:6 $ kick This is a test.
[12:09:03] Client 6 logged out!
botti@gamelts.nitrado.net:6 [12:09:03] Client Karatek_HD was kicked
botti@gamelts.nitrado.net:6 $
```
![Screenshot 2](https://i.imgur.com/HNlNCIp.png)