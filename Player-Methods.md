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