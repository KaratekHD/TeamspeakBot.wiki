## overview
If you want to handle one specific user, you will have to select it before doing anything else. For this purpose, you should use the `select` command.
## usage
The syntax is pretty simple:
```
select <id>
```
If you don't know the user's ID, fire up [the 'ls' command](https://github.com/KaratekHD/TeamspeakBot/wiki/the-'ls'-command).

### Example:
```
botti@gamelts.nitrado.net:~ $ select 3
You selected Karatek_HD.
botti@gamelts.nitrado.net:3 $ 
```
### troubleshooting
You may see an error message like this:
```
botti@gamelts.nitrado.net:~ $ select 2
2019-10-13 11:56:37.902 [DEBUG] TS3 command error: {msg=invalid clientID, id=512}
[11:56:37] TS3CommandFailedException, maybe the client is not online? (Error 401)
botti@gamelts.nitrado.net:~ $ 
```
This means that the client you want to select is not online. Again, fire up `ls`.