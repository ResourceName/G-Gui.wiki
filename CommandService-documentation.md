# What IS it?

The CommandService is what handles all the commands in G-Gui, as well as extension commands.

It is located in game.ServerScriptService.GGuiRuntime.CommandService

![image](https://github.com/user-attachments/assets/7ba6774e-33c9-4ced-8285-560c2b88f75b)


It also handles the prefix, and executing remote commands.

## CmdList

The CmdList is located in game.ServerScriptService.GGuiRuntime.Commands.CmdList.

It is the default table for all commands built into G-Gui. Extension commands are also parented to CmdList.
# Functions

## ```CommandService.InitializePlayer(player)```

Initializes the player to be able to listen for commands, execute the commands and creates the GGuiProfile [a folder that hosts some user settings]


## ```CommandService.InitializeAllPlayers()```
Initializes all players in the game.

_**This should NOT BE CALLED**_ unless GGuiRuntime is disabled, or you want to reregister it again.

## Running commands remotely

Commands can be executed from both the client and the server using these functions.


The event for firing LocalCommands is at ```game.ReplicatedStorage:WaitForChild("G-GUI"):WaitForChild("Events"):WaitForChild("LocalCommandEvent")```.

The event for firing ServerCommands is at ```game.ReplicatedStorage:WaitForChild("G-GUI"):WaitForChild("Events"):WaitForChild("CommandEvent")```.

Local events can be fired with code similar to this:

```
local cmdevent = game.ReplicatedStorage["G-GUI"].Events.LocalCommandEvent
local commandData = {
	playerInstanceFinder = game.Players.LocalPlayer.Name,
	commandText = "unfly " .. game.Players.LocalPlayer.Name
}
cmdevent:FireServer(commandData)
```

```local cmdevent = game.ReplicatedStorage["G-GUI"].Events.LocalCommandEvent``` is what the event you want to fire is. You should correspond it with what side the script is running on, server or client.

```playerInstanceFinder``` is the player's name. For this instance, it is game.Players.LocalPlayer.Name as it is situated in a LocalScript. Replace it with whatever you want though

```commandText``` is what command you want to execute.

Think of it like running a command via chat, where you'd go:

```'explode gr```

It works similar to that, except you need to specify the full name, and if the command requires extra parameters like ```"message" .. user .. "Remember to go to the game!``` you must include those parameters. A name doesn't have to be specified for commandText, like ```announce The game starts in 5 minutes!```

*The player will recieve error messages, not warnings in the console. Make sure your code is working right.*

The CommandService will account for both extension commands and normal commands, so you can use both.


