# How to enable / disable
Player time tracking is enabled by default, you can change this by setting `Config.Player.trackPlaytime` in the server's config to false / true.

# What data is saved
This feature will save:
* Total Playtime
* Sessions
* Average Playtime (Total Playtime / Sessions)

***
# How to get the data?
```
local totalTime = playerClass:getData("Total","timeTracking");
local joinTick = playerClass:getData("joinTick","timeTracking");
local Average = playerClass:getData("Average","timeTracking");
local Sessions = playerClass:getData("Sessions","timeTracking");
```

**joinTick** is the moment where the player joined your game, when the player leaves, the current session time will be calculated and added to the total playtime.

Average Playtime is calculated when the player joins and when the player leaves