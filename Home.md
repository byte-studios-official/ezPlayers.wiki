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

Value is the value of the data

Public means that there is an instance of this data in the player instance.
You can find supported types in the [:createData() method](https://github.com/byte-studios-official/ezPlayers/wiki/Player-Methods#playercreatedatadataname-stringdatavalue-anydatacategory-stringsavedata-booleancreateinstance-booleanordereddata-boolean)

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



# Moderation Log
