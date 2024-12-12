# **What IS MessageService?**

MessageService is a ModuleScript defined in game.ServerScriptService["GGuiRuntime"].MessageService and handles messaging functions.

It can be used to push notifications through to the player with:

`A maximum of 4 buttons`

`Text`

`An image`

`An event for if it returns a specific button`

`A message type`

## **Parameters**

Here are your standard parameters:
```
local params = {
	buttonCount = 4,
	Image = "0",
	CloseAllowed = true,
	Time = 20,
	messageText = "Text",
	button1Text = "Button 1",
	button2Text = "Button 2",
	button3Text = "Button 3",
	button4Text = "Button 4"
	targetPlayerName = plr.Name
}	 
local result = messageapi.Message(params)
if result == "Response1" then
	print("4")
elseif result == "Response2" then
	print("4")
elseif result == "Response3" then
	print("4")
elseif result == "Response4" then
	print("4")
end
```

Let's disect!

```buttonCount = 4,``` 

This indicates the current button count that will appear on the message that the user can select. Does not include close button.

```Image = 0,```
You can add a custom image ID, or a function.
For example, the ID part of ```rbxassetid://8219829213``` or the function to get a users picture, like ```Players:GetUserThumbnailAsync(".. player.UserId .. ", Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size420x420)```

```CloseAllowed = true``` 

If set to true, allows for the close button to appear. IF clicked, returns "ResponseClose"

```Time = 20,```

The amount of time that the message will show up for, in seconds. If it times out, it will return "ResponseTimeOut".

```messageText = "Text",``` 

The main text that will appear on the image.

```button1Text = "Button 1",
button2Text = "Button 2",
button3Text = "Button 3",
button4Text = "Button 4"
```

The text that appears on each button.
If you include "button4Text" for example and only have 3 buttons, you can remove button4Text because it won't be used.