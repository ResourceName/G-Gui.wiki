# What is it?

The LogService is a ModuleScript that automatically handles logging in G-Gui, with the 'logs command.

LogService is located in game.ServerScriptService.GGuiRuntime.LoggingService

![image](https://github.com/user-attachments/assets/7e22662d-bef6-4de5-aa08-e0b35948fd00)


# Functions

## ```LogService.AddEntry(entryAdder, message, messageType)```

Adds an entry into the LogService.

Here's an example of it being added:
```LogService.AddEntry(player.Name, message, "PLAYER")```

### What those  do

```player.Name``` is the entryAdder function, and specifies in a string who added the log.

```message``` is the contents of the log.

```"PLAYER"``` is one of the color types. You can see the color types below.

## ```LogService.GetColor(type)```

Returns the Color3 value of the color type, or gray.

## ```LogService.GetEntries(type)```

Returns a table full of the entries of the particular type.
IF you specify one of the Color types, it will only filter out ones with the ColorType.
Else, if type is equal to ```"all"``` then it will list out all entries.

# Color types

Here are the types:

```
local ColorMappings = {
    debug = Color3.fromRGB(255, 0, 0),
    player = Color3.fromRGB(0, 255, 0),
    info = Color3.fromRGB(24, 132, 248),
    chat = Color3.fromRGB(103, 103, 103),
    warning = Color3.fromRGB(255, 255, 0),
    error = Color3.fromRGB(255, 0, 255),
}

If you specify a Color type that isn't defined, it'll default to gray.

Debug will not appear unless you enable DebugLogs in loader settings.
```