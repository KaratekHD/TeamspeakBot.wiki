## overview
The `say` command will broadcast a string to the entire server.
## usage
The `say` command has a very simple syntax:
```
say <text>
```
For example, printing the line "Hello World!" would be:
```
botti@gamelts.nitrado.net:~ $ say Hello World!
[11:16:26] Broadcasted ' Hello World!'
botti@gamelts.nitrado.net:~ $
```
![Screenshot](https://camo.githubusercontent.com/58926a736b8307b40208b0bd26063ce676ee9d4d/68747470733a2f2f692e696d6775722e636f6d2f795762346a6a432e706e67)
### WARNING
Since this is an unstable version, the bot will crash if you give the `say` command no arguments:
```
botti@gamelts.nitrado.net:~ $ say
[11:46:05] Usage: say <text>
2019-10-13 11:46:05.833 [DEBUG] TS3 command error: {msg=invalid parameter size, id=1541}
Exception in thread "main" com.github.theholywaffle.teamspeak3.api.exception.TS3CommandFailedException: A "sendtextmessage" command returned with a server error.
>> invalid parameter size (ID 1541)
        at com.github.theholywaffle.teamspeak3.api.CommandFuture.checkForFailure(CommandFuture.java:415)
        at com.github.theholywaffle.teamspeak3.api.CommandFuture.getUninterruptibly(CommandFuture.java:356)
        at com.github.theholywaffle.teamspeak3.TS3Api.sendServerMessage(TS3Api.java:3974)
        at com.karatek.teamspeakbot.console.commands.commandSay.execute(commandSay.java:36)
        at com.karatek.teamspeakbot.console.Console.startConsole(Console.java:58)
        at com.karatek.teamspeakbot.main.Main.main(Main.java:163)
```
The only way to stop the bot is sending it a private text message with the command `!exit`.