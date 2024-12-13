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

The settings folder is a configuration in the G-Gui loader with lots of settings. Let's cover them all.


`DebugLogs` - BoolValue - Allows for debug logs to be shown in the `'logs` command. Used for diagnostic purposes only.

`ServerLock` - NumberValue - Locks the server to the specified numerical rank. **_SHOULD REALLY ONLY BE USED IN THE GGUIRUNTIME COMMANDS_**, but if you really want to, go ahead.

`Prefix` - StringValue - The current default prefix `CommandService` uses, and the prefix that is set when a new player joins without registered data

`InStudio` - BoolValue - Deprecated in build 0.0.5 Alpha, this was originally to indicate if the user was in studio. Now does not exist and function.

`BTools` - Folder - If `Building Tools by F3X` is inserted into this folder, it will allow for the `'btools` command to be run properly.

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