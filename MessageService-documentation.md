# **What IS MessageService?**

MessageService is a ModuleScript defined in game.ServerScriptService["GGuiRuntime"].MessageService and handles messaging functions.

![image](https://github.com/user-attachments/assets/54033710-d420-4d52-8d65-51c600542bf5)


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

## **What these do**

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

```
button1Text = "Button 1",
button2Text = "Button 2",
button3Text = "Button 3",
button4Text = "Button 4"
```

The text that appears on each button.
If you include "button4Text" for example and only have 3 buttons, you can remove button4Text because it won't be used.

```targetPlayerName = plr.Name```

The name of the player you want the message to appear for.
If you want to cycle for each players, do a loop with each player's name replacing plr.Name.
Player objects WONT work.

```
local result = messageapi.Message(params)
```

The local variable for the message.

It can be one of the types listed in **"Message types"**.

If you want to read what the user clicked, add ```local result =```.

```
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

The responses. There are also 2 more additional responses, ```"ResponseClose"``` and ```"ResponseTimeOut"```, which you can read at above.

## Message types

There are 6 message types, which each have a different sound [specified in the settings folder] and look.

### Error
![image](https://github.com/user-attachments/assets/cd06fd0d-fcaa-4101-bea2-3f62305bb981)

```messageapi.Error(params)```

### Warning
![image](https://github.com/user-attachments/assets/4fb5bca5-d552-4fbe-81ad-c9f31e6b9b0e)


```messageapi.Warning(params)```

### Success
![image](https://github.com/user-attachments/assets/7730762f-b072-4712-b3df-ac5b38fcf4b5)


```messageapi.Success(params)```

### Info
![image](https://github.com/user-attachments/assets/064b3784-0dc5-4e8d-8177-7a68630f0635)

```messageapi.Info(params)```

### Question
![image](https://github.com/user-attachments/assets/ad747f72-3f0b-4a95-8c72-f5605d3eaab8)

```messageapi.Question(params)```

### Message

Variant 1

![image](https://github.com/user-attachments/assets/b0f04243-cb6b-41e0-a126-403eb143089b)

Will default to this one if no image is specified

Variant 2

![image](https://github.com/user-attachments/assets/ec20f9fe-eb91-49ae-b4ff-fac23ee98746)

Will default to this one if an image is specified


```messageapi.Message(params)```

# Example message [with all features]

![image](https://github.com/user-attachments/assets/e55d2471-85ad-4f3c-9aef-6c34b4f8cdeb)

