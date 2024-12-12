# What are they?

Extensions are a way of adding new content, commands, and whatever else you can think of to G-Gui.
They can be published on the Marketplace too and are very easy to insert, making them like am app system for a smartphone.

## """""""Types"""""""
There is generally 3 types of [creating] extensions.
Private, Public, and Marketplace.

### Private is just, nobody can see it exists but it exists and works.
### Public is that it exists but its for your game only.
### Marketplace is that it is published on the marketplace and anyone can use it.

## Why do they exist?

I made Extensions for G-Gui because I found it rather hard to add new commands to G-Gui. It was a large hassle to add commands to HD Admin, and I don't even know if you can add commands for Kohl's or Adonis. So I made extensions simple.

# Creating an extension

First, take the asset from https://create.roblox.com/store/asset/133542009031632/GGui-Example-Extension and add it into your Roblox game.

This is the extension template, what you will use in your extension. Let's now cover everything.

## GGuiExtensionCheck

This toggles if the extension is enabled with the BoolValue.

## ExID

A unique identifier for your extension. Make it unique, otherwise it can interfere with other extensions.
A bad ExID would be 1, a good one would be 1293028390273654947

## Assets

A folder for all your assets.

When your extension is initialized, it will be moved to game.ReplicatedStorage["G-GUI"].ExtensionFiles.YourExID.Assets

## ExtensionInit

Located in the Assets folder, it is what your extension will do when it is initialized.

By default, it contains this code:

```
local metadata = {}

function metadata.Initialize()
	print("Insert extension code here!")
end


return metadata
```

Feel free to add anything you want into this function.

## ExtensionCommands

This is a MAJOR component.

This specifies all the commands that your extension will have.
If you don't want any commands, put this in it:

```
local cmds = {}
cmds.Commands = {}
return cmds
```

By default, this will be the only command:
```
ExampleCommand = {
		RankLevel = 1,
		Description = "Command description",
		Creator = "Insert creator name here",
		OtherPeople = 2,
		ParseTargetAsInfo = false,
		ShowOnList = true,
		ExName = "ExampleCmdUsagehere",
		ExID = "0",
		Alias = {"InsertAlternateCommandNames"},
		Function = function(player, target, info)
			print("Command activated!")
		end
	}
```

### All components

#### ExampleCommand

This is the general name of the command, and the housing of all of the command data. You should make this unique, because it will be your command name [what is executed when you do ```'ExampleCommand```] when there is no alias.

#### RankLevel

The rank required to execute the command [numerically]. Will be affected by ranks in the loader settings Rank folder

#### 
