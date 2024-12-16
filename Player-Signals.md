# Player.teamChanged
Fires when the player Team changes
***
# Player.characterAppearanceLoaded
This event fires when the full appearance of a [Player.Character](https://create.roblox.com/docs/reference/engine/classes/Player#Character) has been inserted.
***
# Player.Died
Fires when the player has died
***
# Player.Spawned
Fires when a player's character spawns or respawns.
***
# Player.Despawning
Fires right before a player's character is removed.
***
# Player.Chatted
Fires when a player chats in-game using Roblox's provided chat bar.
***

Use signals like this:
`Player.SIGNAL:Connect(function() yourcodehere end)`
Replace SIGNAL with your signal (Chatted,Despawning,Spawned,Died etc.)