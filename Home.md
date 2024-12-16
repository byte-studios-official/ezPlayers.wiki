![ezPlayersLogo](https://github.com/user-attachments/assets/ab9a11ec-7a71-4bcf-87aa-62fffa75797c)

***
# Official documentation for the "ezPlayers" Roblox library.
A developer-friendly library for extending Roblox's Players service, providing data management, moderation tools, and utilities through a simple interface.
***

# Data
## How Data is saved
Data is saved in tables, each category has its own table.

Each data in a category is a metatable, with properties:

`On server: {Value = dataValue,Public = publicData or false,Save = saveData or false,orderedData = orderedData or false}; `

`On client: {Value = dataValue,Public = createInstance or false}; `

`Value`: The value of the data

`Public`: If true it means that there is an instance of this data in the player instance.
A new folder named by the dataCategory, and a new Value Instance named by the dataName.
You can find supported types in the [:createData() method](https://github.com/byte-studios-official/ezPlayers/wiki/Player-Methods#playercreatedatadataname-stringdatavalue-anydatacategory-stringsavedata-booleancreateinstance-booleanordereddata-boolean)

`Save`: if set to true the data will save

`orderedData`: if set to true and `Save` is set to true, the data will also safe EXTRA in an ordered data store

## Create Data
To create Data you use the `createData` Method

On server: `local Money = Player:createData("Money",0,"Stats",saveDataBool,publicDataBool,orderedDataBool)`

On client: `local Money = Player:createData("Money",0,"Stats",publicDataBool)`

Money is a metatable with the properties from above.
You dont actually need any of these properties except for `.Value`

## Read Data
`print(Money.Value) --Output = 0`

You can also do this:

`print( Money() ) --Output = 0`

Calling data metatables will return the Value

If you have publicData you can also access the value instance by just doing this:

Money.Instance -- This is the instance (Example: IntValue or BoolValue etc.)

Money.Instance.Value

If you want to use it, you can use it, but its not necessary

## Edit Data
You can also do this to change the value:

`Money -= 1` or `Money.Value -= 1`
`Money += 1` or `Money.Value += 1`
`Money *= 2` or `Money.Value *= 2`
`Money /= 2` or `Money.Value /= 2`
`Money ^= 2` or `Money.Value ^= 2`
`Money %= ...` or `Money.Value %= ...`
`Money // 2` or `Money.Value //= 2`

To compare values you HAVE TO DO this instead:

`if Money.Value == 0 then ...`

or

`if Money() == 0 then ...`

this wont work:
`if Money == 0 then ...`

## Loading Data
This has to be done on server.
use the [player:loadData()](https://github.com/byte-studios-official/ezPlayers/wiki/Player-Methods#playerloaddata) method, to load the player data.
This will loop trough EACH dataCategory, and will check what data is marked to save `(Save is true)`

## Datastore
The used datastore is the `dataCategory` (`:GetDataStore(dataCategory)`)

The used key is the `player.userId`

It saved the data in tables like this:

`dataCategory = {dataName1 = value,dataName2 = value,dataName3 = value}`

## Ordered Datastore
This is a bit different than normal data saving.
Keep in mind that if you set the `orderedData` boolean at data creation to true, it WILL STILL SAFE NORMALY, and ALSO SAFE **EXTRA** IN AN ORDERED DATASTORE.

The used datastore is the `dataCategory#dataName` (`:GetOrderedDataStore(dataCategory.."#"..dataName) `)
The used key is the `player.userId`

## Data Issues
Example: if you create data with the name "testData" in a category called "testCategory", and its a vector3 and you save it, and later replace it with a different type, for example a number, this will cause problems, you have to remove the data from the datastore first!

You can remove this by yourself using [:RemoveAsync()](https://create.roblox.com/docs/reference/engine/classes/GlobalDataStore#RemoveAsync).
Or use [player:RemoveData()](https://github.com/byte-studios-official/ezPlayers/wiki/Player-Methods#playerremovedatadataname-stringdatacategory-stringdeletesaved-boolean)

# Moderation Log
The moderation log shows the player's kicks, warnings & bans

you can get the moderation log by using the [player:getModerationLog() method](https://github.com/byte-studios-official/ezPlayers/wiki/Player-Methods#playergetmoderationlog)

This will return a table with the Warnings (table.Warnings) ,Kicks (table.Kicks) & Bans (table.Bans)
