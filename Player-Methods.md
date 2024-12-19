# Data Methods
## Player:createData(dataName: string,dataValue: any,dataCategory: string,saveData: boolean,createInstance: boolean,orderedData: boolean)
`server only`

`dataName: string`: Name of the data to create

`dataValue: any`: The value of the data

`dataCategory: string`: The `dataCategory` where the data will be created

`saveData: boolean`: if true, the data will save

`createInstance: boolean`: if true, a folder named by the dataCategory inside the `player.instance` will be created (if not existing already)
And a new Value Instance will be created, named by the dataName.

`orderedData: boolean`: if true, the data will also save in an ordered datastore


`createInstance` Supported Data Types:
`Ray`,`Vector3`,`Vector2`,`CFrame`,`Instance`,`Color3`,`String`,`Boolean`,`Number`,`Vector`

Other data types will not work with if this parameter is set to true!

`orderedData`:
This will only work if `saveData` is set to true.
The data will save normal, but will **ALSO SAFE IN AN EXTRA ORDERED DATASTORE**

[Read about data saving here](https://github.com/byte-studios-official/ezPlayers/wiki/Data)
***
## Player:getData(dataName: string,dataCategory: string, requestOnServer: boolean)
`dataName: string`: Name of the data

`dataCategory: string`: The `dataCategory` where to search for the `dataName`

`requestOnServer: boolean`: **Only available for** `CLIENT`, if true, it wont search local client data, it will send a request to the server to get the data, and will wait for a response (`false` = no data found or `table` data content), note that this will return the server data format, but it wont have an effect on your data

***
## Player:createData(dataName: string,dataValue: any,dataCategory: string,publicData: boolean)
`client only`

The same as the server version, but with `orderedData` and `saveData` parameters removed
***
## Player:setData(dataName: string,newData: any,dataCategory: string)
`dataName: string`: Name of the data to set

`newData: any`: New value of the data

`dataCategory: string`: Name of the category, which contains dataName.

If you data is public, make sure the newData has the same type.

Example: Your public data is a vector3, and your newData is a number - This will not work

Example: Your public data is a vector3, and your newData is also a vector3 - This will work
***
## Player:removeData(dataName: string,dataCategory: string)
`dataName: string`: Name of data to delete

`dataCategory: string`: Name of the category, which contains dataName.

!THIS WILL REMOVE SAVED DATA!

***
## Player:loadData()
`server only`

Loads the player data.

Call this, after you created the player data.

This will loop trough each `dataCategory`, and load all data which has `saveData` set to `true`
***
## Player:saveData()
`server only`

This will safe all user data, which has saving set to true
***
# Moderation Methods
## Player:Kick(kickMessage: string,saveInModerationLog: boolean)
`server only`

Kicks the player from the game.

`kickMessage: string`: the kick message, which is a string. `optional`

`saveInModerationLog: boolean`: if true, the kick will save in the player's moderation log `optional`
***
## Player:Ban(banMessage: string,banDuration: number,privateReason: string)
`server only`

Bans the player using [Roblox's ban api](https://create.roblox.com/docs/reference/engine/classes/Players#BanAsync)

`banMessage: string`: the ban message that the banned player sees. `optional`

`banDuration: number`: the ban durationn in seconds, if this is nil, its permanent (-1) `optional`

`privateReason: string`: the ban reason that only the developer can see at the Ban Management Dashboard `optional`

Instead of typing the seconds in by yourself you can use this: [banDurations](https://github.com/byte-studios-official/ezPlayers/wiki/Service-Properties#servicemoderationbanduration-table)

[How to unban a player](https://github.com/byte-studios-official/ezPlayers/wiki/Service-Methods#serviceunbanuserid-number)

***
## Player:Warn(kickPlayer: boolean, kickMessage: string)
`server only`

Warns the player.
Players get automaticly banned after a specific amount of warnings (you can change this in the config, default is 3)

`kickPlayer: boolean`: if this is true, the player gets kicked

`kickMessage: string`: the kick message, if `kickPlayer: boolean` is true, if this message is nil, it uses the default `warnKickMessage` from the config.
***
## Player:getModerationLog()
Returns a table: `{Warnings = X: number,Bans = X: number,Kicks = X: number}`
Example: if a player got warned 3 times it shows 3 warnings (table.Warnings), if a player got banned 2 times it shows 2 (table.Bans) etc.
***
# Methods that interact with the Character & Humanoid
## Player:Kill()
Kills the Player
***
## Player:Damage(Damage: number)
Deals `Damage` to the Player
***
## Player:Teleport(Target)
`Target` can be: `Vector3` | `CFrame` | `playerClass`
***
## Player:Freeze(Duration: number)
`Duration: number` can be nil - this is the amount of seconds the player will be frozen until being unfrozen again

If Duration is set to a negative number ( `< 0` ) then this means the player will not unfreeze until death/respawn or until the :Unfreeze() Method is called.

If Duration is nil, the lib will set the number to -1, this means the player will not unfreeze until death/respawn or until the :Unfreeze() Method is called.

Freezing the player will set the [isFrozen](https://github.com/byte-studios-official/ezPlayers/wiki/Player-Properties#playerisfrozen) property to `true` - Unfreeze or Death/Respawn will set the property to `false`
***
## Player:Unfreeze()
This will unfreeze the player, and set the [isFrozen](https://github.com/byte-studios-official/ezPlayers/wiki/Player-Properties#playerisfrozen) property to `false`
***
# Other Methods
## Player:getPing()
Returns the isolated network latency of the [Player](https://create.roblox.com/docs/reference/engine/classes/Player) in seconds.
***
# Roblox Default Methods
***
## Player:getFriendsOnline()
***
## Player:hasAppearanceLoaded()
***

## Player:distanceFromCharacter(Point: Vector3)
***

## Player:clearCharacterAppearance()
***

## Player:isInGroup(groupId: number)
***

## Player:getRankInGroup(groupId: number)
***

## Player:getRoleInGroup(groupId: number)
***

## Player:loadCharacter()
***

## Player:isVerified()
***

## Player:isFriendsWith(userId: number)
***

Let me know if you need further adjustments or additional formatting!