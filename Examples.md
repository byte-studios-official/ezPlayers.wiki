# Info
This page is still in work, I will try to add more examples to it

# Server Examples

## Detect when a player joins & leaves the game
```
local Players = require(script.Parent.ezPlayersServer); --ezPlayersServer Module Script
Players.playerAdded:Connect(function(Player) --Assign a function to the playerAdded signal
	print(Player.Name.." joined the game!")
end)

Players.playerRemoving:Connect(function(Player) --Assign a function to the playerRemoving signal
	print(Player.Name.." left the game!")
end)
```
As you can see, there is no difference between this module and the roblox player service, except for the syntax and the player parameter.

Syntax: Roblox player service: `.PlayerAdded`, ezPlayers: `.playerAdded`

Player Parameter: Roblox player service: `Player: Player`, ezPlayers: `Player: table` ([playerClass](https://github.com/byte-studios-official/ezPlayers/wiki/Player-Class))

## Create,Load & Edit Data
We have following scenario: 

We want to save the player wins, and we also want to store it in an ordered datastore so we can create a global leaderboard

We also want coins, that save

Then we also want some position data, that does not safe, and we want a instance of it in the player.

And we want data that stores the player deaths, but we dont want to save it.
Example how to use the .Died signal [here](https://github.com/byte-studios-official/ezPlayers/wiki/Examples#editing-data)

### Create & Load Data
```
local Players = require(script.Parent.ezPlayersServer); --ezPlayersServer Module Script
Players.playerAdded:Connect(function(Player) --Assign a function to the playerAdded signal
	--Creating Data--
	-- :createData(dataName,dataValue,dataCategory,saveData,createInstance,orderedData)
	local Wins = Player:createData("Wins",0,"Stats",true,false,true);
	--We want the wins to save, and also save them extra in an ordered datastore
	
	local Coins = Player:createData("Coins",0,"Stats",true,false,false);
	--We want the coins to save only
	
	local Deaths = Player:createData("Deaths",0,"Stats",false,false,false);
	--We dont want to save the deaths
	
	local somePosition = Player:createData("somePos",Vector3.new(),"Stats",false,true,false);
	--We dont want this position to save, but we want an instance of it
	
	--Load Data--
	--Now since we created all important data we can load it, if the player has already some data saved--
	Player:loadData()
end)
```

### Editing Data
```
local Players = require(script.Parent.ezPlayersServer); --ezPlayersServer Module Script
Players.playerAdded:Connect(function(Player) --Assign a function to the playerAdded signal
	--Creating Data--
	-- :createData(dataName,dataValue,dataCategory,saveData,createInstance,orderedData)
	local Wins = Player:createData("Wins",0,"Stats",true,false,true);
	--We want the wins to save, and also save them extra in an ordered datastore
	
	local Coins = Player:createData("Coins",0,"Stats",true,false,false);
	--We want the coins to save only
	
	local Deaths = Player:createData("Deaths",0,"Stats",false,false,false);
	--We dont want to save the deaths
	
	local somePosition = Player:createData("somePos",Vector3.new(),"Stats",false,true,false);
	--We dont want this position to save, but we want an instance of it
	
	--Load Data--
	--Now since we created all important data we can load it, if the player has already some data saved--
	Player:loadData()
	
	--Add Wins--
	print(Wins()) --Output: 0 (if there was no saved data before)
	print(Wins.Value) --The same as the line above
	addWin(Player) --Add +1
	print(Wins()) --Output 1 (if it was 0 before)
	print(Wins.Value) --The same as the line above
	--You can also output a value using .Value (example: Wins.Value), but calling it also works
	--Add Deaths--
	Player.Died:Connect(function()
		Deaths += 1;
		--Or you can use: Deaths.Value += 1;
		print(Deaths())
	end)
	
end)

function addWin(Player) 
--This is just a test function, to simulate a player win, the parameter is an ezPlayers player class, if you have a player instance you can convert it
	local Wins = Player:getData("Wins","Stats")
	Wins += 1;
	--Or you can use: Wins = Player.Data.Stats.Wins
	--Wins.Value += 1;
end
```

### Saving Data
Data does automaticly safe when the player leaves, but you can also use [player:saveData()](https://github.com/byte-studios-official/ezPlayers/wiki/Player-Methods#playersavedata) to save it

### Saving Vector3, CFrame, Colors
`local somePosition = Player:createData("somePosi",Vector3.new(),"Stats",true,true,false);` <- This will not work because you cant store Vector3 Values inside a datastore.
To make it work you have to convert it into a table.
```
local myPosition = Vector3.new(5,15,9)
local somePosition = Player:createData("somePosi",{X = myPosition.X,Y = myPosition.Y,Z = myPosition.Z},"Stats",true,false,false)
```
If you want to make a instance of it you have to create data again:
```
local myPosition = Vector3.new(5,15,9)
local somePosition = Player:createData("somePosi",{X = myPosition.X,Y = myPosition.Y,Z = myPosition.Z},"Stats",true,false,false)
local somePosi = Player:createData("newPos",Vector3.new(somePosition().X,somePosition().Y,somePosition().Z),"Stats",false,true,false);
```

## Converting a Player instance into a ezPlayers player class
Just in case you have a player instance (`Player: Player`) you can convert the instance into an ezPlayers player class using the service method [:getPlayerClass(Player: Player)](https://github.com/byte-studios-official/ezPlayers/wiki/Service-Methods#servicegetplayerclassplayer-player)

If it returns nil, it means the class has not been created yet




