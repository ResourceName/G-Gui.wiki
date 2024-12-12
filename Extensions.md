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

Instructions have also been provided on ExtensionCommands itself too, but this is easier to follow.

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

#### Description

Self explanatory. It's the command description.

#### OtherPeople

This one is rather confusing.
"OtherPeople" is a value which is similar to RankLevel, but if the user is attempting to run the command on someone else and it doesn't meet the OtherPeople value, it will reject the request.

#### ParseTargetAsInfo

If enabled, ```target``` will become an info string. Specifically, the word right after the command name like ```'ExampleCommand goober``` where it'd be goober. Can be combined with info to provide full fledged strings like ```'ExampleCommand The Cat``` would be "The Cat"

#### ShowOnList

Determines if the command shows on the CommandList in ```'cmds```.

#### ExName

How your command name will show on the command list. For example...

```ExName = "ExampleCommand [player] [egg]"```

#### ExID

This is mandatory. Match it with your ExID.

#### Alias

Other names you can do to execute the command.
Like, ExampleCommand2

#### ```Function = function(player, target, info)```

How the function will be executed.
If you don't need an additional information string, use info. Else,```player``` and ```target``` are mandatory.

Anything inside that function is what will happen when the command is executed.

### Adding commands

To add more commands, modify the ```}``` at the end of the command to ```},``` and copy-paste your command down.

**_*The last command MUST end with } because it's a table.*_**

For example..

```
ExampleCommand1 = {
	RankLevel = 1,
	Description = "Command description 1",
	Creator = "Insert creator name here 1",
	OtherPeople = 2,
	ParseTargetAsInfo = false,
		ShowOnList = true,
	ExName = "ExampleCommand1",
	ExID = "12931203",
	Alias = {"ExampleCommand1"},
	Function = function(player, target, info)
		print("Command 1 activated!")
	end
},
ExampleCommand2 = {
	RankLevel = 1,
	Description = "Command description 2",
	Creator = "Insert creator name here 2",
	OtherPeople = 2,
	ParseTargetAsInfo = false,
		ShowOnList = true,
	ExName = "ExampleCommand2",
	ExID = "12931203",
	Alias = {"ExampleCommand2"},
	Function = function(player, target, info)
		print("Command 2 activated!")
	end
},
ExampleCommand3 = {
	RankLevel = 1,
	Description = "Command description 3",
	Creator = "Insert creator name here 3",
	OtherPeople = 2,
	ParseTargetAsInfo = false,
		ShowOnList = true,
	ExName = "ExampleCommand3",
	ExID = "12931203",
	Alias = {"ExampleCommand3"},
	Function = function(player, target, info)
		print("Command 3 activated!")
	end
}
```

## ExtensionMetadata

This is ANOTHER major component, and is required for your extension to function.

It is like a profile of your extension that G-Gui reads from and uses to process things like commands, design, and other things from your extension.
It should be filled out.

Here's the default contents:

```
local metadata = {}

metadata.Info = {
	ExVersion = "1",
	ExDescription = "Extension Description",
	ExCreator = "Extension Creator",
	ExName = "Example Extension",
	ExIcon = "107151070496570",
	ExShowOnExtensionList = true,
	ExDesignedForVersion =  0,
	ExID = 0,
	ExMetaDataVer = 1
}

return metadata
```

Let's cover all of the data.

### ExVersion

The version of the extension, like 1.0.0. This should be a string.

### ExDescription

The description of what your extension does. Make it short or long, I don't care. Like..

```ExDescription = "Automatically shows this GUI when a user joins"```

### ExCreator

The creator of the extension. You should put your community name, group name, or company name here!

### ExName

VERY IMPORTANT! This is the name of your extension. Put it to whatever you want.

### ExIcon

This is the icon of your extension. To set an icon, take the ID off of a ```rbxassetid://``` URL and paste it in. Like, for example if you had ```rbxassetid://91294312094``` you would set it to ```91294312094```.

### ExShowOnExtensionList

This toggles if the extension will show on the extension list. It's useful if you're adding your own commands and don't want it to be shown to the player that it's an extension.

### ExDesignedForVersion

This should be set to the G-Gui version, but you remove all dots.

For example, if your version was ```0.2.0 Release Preview``` you'd put ```20```, or if it was ```1.0.2``` you'd put ```102```.

### ExID

Self explanatory. Set it to your ExID.

### ExMetaDataVer

_**DO NOT CHANGE THIS!**_ It is what G-Gui uses to determine how to run your extension and bring up compatibility warnings. If you set it to a higher or lower version it may break your extension!


## Creating your extension

Fill out the files with all of the things that have been provided.
If you don't know what something is, take a look at the above document.

### Wait, but I want to put a Client Command!

Sorry mate, they don't exist in G-Gui. Maybe just make it so that when a new plyer joins or for every player in the server, copy a LocalScript over that contains your local function. 

### Key notes

#### Making it Marketplace
To make it marketplace, you should fill out your extension metadata and set it to be visible and active, and that it shows on the list. Put a custom icon and all of that, then when your extension is done, publish it to the Creator Marketplace and say it's done.

#### Making it public

Fill out your information and all of that, you don't really need to make it visible on the list.

#### Making it private

Hide everything.

### How do I implement functionality restricted to G-Gui? Like those custom messages and the RankSevice and CommandService and all of that?

View the rest of the documentation that highlights the service you need!

### What happens if I have the same ExID as another person?

It will break both of your extensions.

Don't.