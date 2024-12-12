# What IS the RankService?

The RankService is what automatically registers the person and creates their user rank for other resources to view.

It is situated in game.ServerScriptService.GGuiRuntime.RankService

![image](https://github.com/user-attachments/assets/7e24660e-3725-4281-acdf-9e7ac4a2ebbf)


It checks the rank from DataStore, if the server is locked, sets the rank to said value, and if they're the owner and the rank is not the highest it'll make the owner's rank the highest.

It also has group support!

# Functions

### ```RankModule.InitializePlayer(plr)```

Initializes the player into the RankService with a player object.

_**This should NOT BE CALLED**_ unless GGuiRuntime is disabled, or you want to reregister it again.

### ```RankModule.InitializeAllPlayers()```

Initializes all players in the game.

_**This should NOT BE CALLED**_ unless GGuiRuntime is disabled, or you want to reregister it again.

### ```RankModule.GetUserRank(playername)```

Returns the player's current rank as a number.

### ```RankModule.GetRankName(ranknumber)```

Returns the name of the rank, specified on the rank number.

### ```RankModule.GetHighestRank()```

Returns the highest rank in the settings numerically, e.g. Owner.