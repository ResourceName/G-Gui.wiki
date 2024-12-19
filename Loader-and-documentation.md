# Huh? What is it?

The loader [at https://create.roblox.com/store/asset/140726902702135/GGui-Admin] loads the MainModule [https://create.roblox.com/store/asset/97846481879289/GGui-MainModule] into the game for deployment and setup of the G-Gui system.

It consists of:

### A check

The object named "Check" verifies it is G-Gui, and if disabled makes it so that G-Gui is disabled

### ThumbnailCamera

The ThumbnailCamera only exists when the model is initially inserted, and is used for positioning the Thumb for the model's thumbnail.

### "Thumb"

The Thumb object is what you see on the creator page for G-Gui's loader. It represents the logo and is positioned with ThumbnailCamera.

### Loader

The "Loader" script automatically inserts G-Gui into the game using `require()`. Here is the content of the latest loader:

```
local StandardassetId = 97846481879289
local loaderFolder = game.Workspace
local check = game.ServerScriptService:FindFirstChild("GGuiRuntime")
local allowlocaltesting = false
local quickcheck = game.Workspace:FindFirstChild("MainModule")
local havingtrouble = script.Parent.Settings:FindFirstChild("AAA - Having trouble?")
if havingtrouble then
	havingtrouble:Destroy()
end
if not check then
	if allowlocaltesting == true then
		if quickcheck then
			local quickcheck2 = require(game.Workspace:FindFirstChild("MainModule"))
			quickcheck2.Initialize(loaderFolder)
		else
			warn("[G-GUI] To do local testing you need to have MainModule inserted! Defaulting..")
			local mainModule = require(StandardassetId)
			wait(1)
			mainModule:Initialize(loaderFolder)
		end
	else
		local mainModule = require(StandardassetId)
		wait(1)
		mainModule:Initialize(loaderFolder)
	end
else
	warn("[G-GUI] Attempted to load twice while G-Gui was already running! Cancelling..")
	return
end
```

To enable local loading, set `allowlocaltesting` to true.

# Settings

The settings folder houses the server settings the owner has picked. The settings are essential for G-Gui to function [besides the loader] and can be modified. To add your own custom settings, you have to add one of the following settings down below into the "Settings" object with your value.

`DebugLogs` - BoolValue - Allows for debug logs to be shown in the `'logs` command. Used for diagnostic purposes only.

`DebugPermissions` - BoolValue - If set to true, it forces for debug permissions to be enabled by default. Else, disabled by default. This is forced.

`PrintCertainLogs` - BoolValue - If enabled, prints logs into the console.

`BackupOnStart` - BoolValue - If set to true, forces the map to be backed up on start. Else, forces the map to NOT be backed up on start.

`ServerLock` - NumberValue - Locks the server to the specified numerical rank. **_SHOULD REALLY ONLY BE USED IN THE GGUIRUNTIME COMMANDS_**, but if you really want to, go ahead.

`Prefix` - StringValue - The current default prefix `CommandService` uses, and the prefix that is set when a new player joins without registered data

`InStudio` - BoolValue - Deprecated in build 0.0.5 Alpha, this was originally to indicate if the user was in studio. Now does not exist and function.

`AAA - Having trouble?` - StringValue - Does not function, but redirects people to the documentation. Feel free to remove it

`Version` - StringValue - The G-Gui version reported. **_SHOULD REALLY ONLY BE USED IN THE GGUIRUNTIME COMMANDS_**, but if you really want to, go ahead.

`InternalVersion` - NumberValue - For the automatic update function to report when it has updated to a new version. If the number in the DataStore is different to InternalVersion it will bring the prompt up. **_SHOULD REALLY ONLY BE USED IN THE GGUIRUNTIME COMMANDS_**, but if you really want to, go ahead.

`LoaderVersion` - StringValue - Carries the G-Gui loader version. **_DO NOT MODIFY OR DELETE THIS!_**

### 'SoundEffects' - Folder with children

Each StringValue in this folder equates to the sound played in the G-Gui messages.

Here are the default values, the names are very important.

`Alert` = "rbxassetid://9120168271"

`Error` = "rbxassetid://9119151818"

`Info` = "rbxassetid://9126072038"

`Message` = "rbxassetid://9125592835"

`Question` = "rbxassetid://9119846318"

`Success` = "rbxassetid://9120134619"

`Warning` = "rbxassetid://9114474617"

### 'Ranks' - Folder with children

The ranks folder houses the rank names and their default numerical values.
If a rank is added or removed, your commands should be modified with the `ModifiedCommands` ModuleScript listed elsewhere on this page.

Ranks follow a numerical value and will be listed as such.

To modify a ranks value, duplicate a rank and change the value of it. To change a rank name, just rename the StringValue.

_This is key for G-Gui to function and **SHOULD NOT** be removed._

Default ranks:

`Player` = 0

`VIP` = 1

`Mod` = 2

`Admin` = 3

`HeadAdmin` = 4

`Co-Owner` = 5

`Owner` = 6

////////////////////////////////////////////

`DefaultRank` - NumberValue - The value of this is the default numerical rank you want to pick. Put this in the Settings folder, not Ranks.

### `PresetRanks` - Folder with children

The PresetRanks folder can hold user ranks without needing a datastore, and can be modifed to whatever you want.

Each rank is a StringValue with the value of said StringValue being a numerical rank, and the name of the StringValue being the player name you want to add.

For example..

`averageasiandad` would have a value of 2 if I wanted to set them to Mod.

Each value in PresetRanks is forced and cannot be changed via DataStore.

### `PresetMorphs` - Folder with children

The PresetMorphs folder can carry whatever you want to put in it. 

Players can morph into whatever character or rig you provided with the `'morph` command and can be seen in the `'morphlist` [which currently doesn't exist but is planned for 1.0.1] command.

### `BTools` - Folder - If `Building Tools by F3X` is inserted into this folder, it will allow for the `'btools` command to be run properly.

### ModifiedCommands - ModuleScript

```
local ModifiedCommands = {}
	ModifiedCommands.Commands = {
		["Example1"] = { ---These are example commands, feel free to change these
			RequiredRank = 0
		},
		["Example2"] = {
			RequiredRank = 0
		},
	}
	
return ModifiedCommands
```

This is a table that can modify the privilege required for every command.


For every command you want to modify, the name of the command will be different compared to the actual name, and you will need to clone a new table. For example, Example1 and Example2 must exist in the same `ModifiedCommands.Commands` table, and the last command must always end with `}` instead of `},`.

You can find all command names in` game.ServerStorage["G-GUI"].Commands` and their default values, or in your Roblox Studio command bar insert 

`print(game.ServerStorage["G-GUI"].Commands:GetChildren())` 

while running the game on the server side and it will give you all the names of the commands.

////////////////////////////////////////////


`RequiredRank` is the rank that will be used for the command instead of the preset rank.

To find out what the value of your rank is, you'll find it in the `PresetRanks` folder.

To disable a command, set `RequiredRank` to -1 and it will no longer appear or function.

_Unless an extension maker has put their command privilege permissions in the Commands folder, this will not apply to extension commands._

# Finishing up

If you want to add a new setting, add one of the settings provided in the explanation into the table.

Everything else is fine.