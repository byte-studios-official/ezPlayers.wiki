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