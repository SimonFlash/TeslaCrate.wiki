TeslaCrate - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.1.3   
Status: Active -> New features and updates are in development  

***

## Command List
`<Required>` - Required argument. Necessary to run any TeslaCrate command  
`[Optional]` - Optional argument. If one is declared, all others must be as well.  

`/TeslaCrate`: Opens the in-game documentation  
`/TeslaCrate DeleteLoc [World] [Position]`: Deletes a crate location  
`/TeslaCrate ForceCrate <Player> <Crate> <Quantity>`: Force redeems a crate  
`/TeslaCrate GiveKey <User> <Crate> <Quantity>`: Gives a user crate keys  
`/TeslaCrate ListCrates`: Lists all crate types  
`/TeslaCrate ListKeys [User]`: Lists a user's crate keys  
`/TeslaCrate Lookup [Flags]`: Queries the crate registry for locations  
`/TeslaCrate SetLoc <Crate> [World] [Position]`: Sets a crate location  

***

## Permission List
`teslacrate.base`: Gives access to `/TeslaCrate` (required for commands)  
`teslacrate.deleteloc.base`: Gives access to `DeleteLoc`  
`teslacrate.forcecrate.base`: Gives access to `ForceCrate`  
`teslacrate.givekey.base`: Gives access to `GiveKey`  
`teslacrate.listcrates.base`: Gives access to `ListCrates`  
 -> `teslacrate.listcrates.all`: Allows `ListCrates` to bypass crate permissions  
`teslacrate.listkeys.base`: Gives access to `ListKeys`  
 -> `teslacrate.listkeys.other`: Allows `ListKeys` to be used on others  
`teslacrate.lookup.base`: Gives access to `Lookup`  
`teslacrate.setloc.base`: Gives access to `SetLoc`  

`teslacrate.crates.<Crate>.base`: Allows use of crate `Crate`  
`teslacrate.crates.<Crate>.nocooldown`: Bypass the cooldown of crate `Crate`

***

## Commands

### TeslaCrate
Usage: `/TeslaCrate`  
Aliases: `TeslaCrate, TCrate, tc`  
Permission: `teslacrate.base`  

Gives access to `/TeslaCrate`. Running this command will display the in-game documentation for TeslaCrate.

***

### DeleteLoc
Usage: `/TeslaCrate DeleteLoc [World] [Position]`  
 -> `World` is the world name of the location  
 -> `Position` is the XYZ position of the location  
Aliases: `DeleteLoc`, `DelLoc`, `Del`, `dl`  
Permission: `teslacrate.deleteloc.base`  

Delete a crate location registered at `World`,`Position`. If no arguments are specified and the user of the command is a player, it will use the player's world and position.

***

### ForceCrate
Usage: `/TeslaCrate ForceCrate <Player> <Crate> <Quantity>`  
 -> `Player` is the name of a Player  
 -> `Crate` is the name of a crate  
 -> `Quantity` is the number of times to redeem  
Aliases: `ForceCrate`, `Force`, `fc`  
Permission: `teslacrate.forcecrate.base`  

Forces the `Player` to redeem the crate `Crate` `Quantity` number of times. This command does not check permissions, cooldown, or keys and is primarily for testing. A command to redeem crates normally is planned for a future update.

***

### GiveKey
Usage: `/TeslaCrate GiveKey <User> <Crate> <Quantity>`  
 -> `User` is the name of a User  
 -> `Crate` is the name of a crate  
 -> `Quantity` is a integer greater than zero  
Aliases: `GiveKey`, `Give`, `gk`  
Permission: `teslacrate.givekey.base`  

Gives the `User` `Quantity` number of keys for `Crate` crate.

***

### ListCrates
Usage: `/TeslaCrate ListCrates`  
Aliases: `ListCrates`, `Crates`, `lc`, `/ListCrates`, `/Crates`  
Permissions: `teslacrate.listcrates.base`, `teslacrate.listcrates.all` 

Lists the crates the user has permission for, or all crates if the user has `teslacrate.listcrates.all`. If the user has the permission `teslacrate.lookup.base`, they will be able to click a listing to lookup that crate.

***

### ListKeys
Usage: `/TeslaCrate ListKeys [User]`  
 -> `User` is the name of a User  
Aliases: `ListKeys`, `Keys`, `lk`, `/ListKeys`, `/Keys`  
Permissions: `teslacrate.listkeys.base`, `teslacrate.listkeys.other`  

Lists the number of **virtual** keys `User` has. If no user is specified and the user of the command is a player, it will use the player.

***

### Lookup
Usage: `/TeslaCrate Lookup [Flags]`  
 -> `Flags` are any number of the following flags-  
   - `-c:Crate`: Name of a crate (ex. -c:tesla)  
   - `-k:Key`: Name of a key (ex. -k:skeleton)
   - `-p:Position`: Position vector (ex. -p:7,42,-13)  
   - `-r:Radius`: Radius around your position (ex. -r:21)  
   - `-w:World`: Name of a world (ex. -w:MiddleEarth)  

Aliases: `Lookup`, `lu`  
Permission: `teslacrate.lookup.base`  

Sorts through the crate registry to find all entries matching the given flags. Running this command without flags will display a list of all registered crate locations on the server.

***

### SetLoc
Usage: `/TeslaCrate SetLoc <Crate> [World] [Position]`  
 -> `World` is the world name of the location  
 -> `Position` is the XYZ position of the location  
Aliases: `SetLoc`, `Set`, `sl`  
Permission: `teslacrate.setloc.base`  

Sets a `Crate` crate location registered at `World`,`Position`. If no arguments are specified and the user of the command is a player, it will use the player's world and position.

***