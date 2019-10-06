View all commands of the plugin.

Command | Permission | Meaning
--- | --- | ---
/f create [name] |	none |	Create a new faction.
/f disband |	none |	Disband your faction.
/f claim	| none |	Claim the chunk you are in for your faction.
/f claim [faction name]	| beastfactions.claim.others |	Claim the chunk you are in for target faction.
/f claim [radius]	| none |	Claim in a radius for your faction.
/f claim [radius] [faction name]	| beastfactions.multiclaim.others |	Claim in a radius for others faction.
/f autoclaim |	none |	Auto-claim land when you walk over wilderness for your faction.
/f autoclaim [faction name] |	beastfactions.autoclaim.others |	Auto-claim land when you walk over wilderness for others faction.
/f fly |	none |	Fly inside your factions land.
/f leave |	none |	Leave your actual faction, i hope you find one better.
/f kick [player name]|	none |	Kicks a player from your faction.
/f invite [player name] |	none	| Invite a player to your faction.
/f invite cancel [player name] |	none	| Cancel an invitation of a player to your faction.
/f join [faction name]	| none	| Join to a faction that has invited you. If the player is admin bypassing he will be able to join to any faction.
/f chat [channel] (Channel must be a relation) |	none |	Open a relation chat.
/f bypass |	beastfactions.admin-bypass	| Start admin bypassing, this will overide any permission.
/f unclaim |	none |	Unclaim the chunk you are standing in from your faction.
/f unclaim [radius] |	none |	Unclaim chunks from your faction in a radius.
/f unclaim [faction name] |	beastfactions.unclaim.others |	Unclaim the chunk you are standing in from the target faction.
/f unclaim [radius] [faction name] |	beastfactions.multiunclaim.others |	Unclaim chunks in a radius from a faction.
/f unclaimall |	none |	Unclaim all of your factions land (requires confirmation).
/f weclaim/worldeditclaim [faction name]|	beastfactions.worldedit.claim |	Claim a world edit selection for a faction (useful for claiming warzone/safezone) WARNING!!! CAN CAUSE LAG WITH HUGE AMOUNTS OF CLAIMS!!!
/f corner |	none |	Shows what factions own the corners of the current world.
/f corner [world name]|	none |	Shows what factions own the corners of the selected world.
/f home |	none |	Go to your factions home.
/f sethome |	none |	Sets your factions home at your current location.
/f listpermissions |	none |	Shows a list with the available faction permissions and their description.
/f perms gui/menu |	none |	Open your faction permissions gui.
/f perms addtoplayer [player name] [permission name]|	none |	Adds the permission to a player.
/f perms addtorole [role name] [permission name]|	none |	Adds the permission to a role.
/f perms addtorelation [relation name] [permission name]|	none |	Adds the permission to a relation, the permission must be relation permissable.
/f perms removefromplayer [player name] [permission name]|	none |	Removes the permission from a player.
/f perms removefromrole [role name] [permission name]|	none |	Removes the permission from a role.
/f perms removefromrelation [relation name] [permission name]|	none |	Removes the permission from a relation, the permission must be relation permissable.
/f map |	none |	Displays the current map.
/f map auto |	none |	Displays the current map every time the player changes of chunk.
/f money |	none |	Displays your faction´s bank balance.
/f money deposite/add [amount] |	none |	Deposits the specified amount of money in your faction`s bank.
/f money withdraw/take [amount] |	none |	Withdraws the specified amount of money from your faction`s bank.
/f near |	none |	Shows near players from your faction.
/f powerboost [player name] [amount]|	beastfactions.powerboost|	Sets the power of a player to the specified amount.
/f reload |	beastfactions.reload|	Reloads the plugin.
/f rename [new name]|	none |	Renames your faction to the new name you want.
/f top |	none |	Displays the current top.
/f top gui|	none |	Displays the current top as a GUI.
/f top progress [progress index]|	none |	Allows you to see the progress of your faction.
/f top progress save |	beastfactions.topprogress.save|	Makes a snapshot of the current top and saves it.
/f top progress recordlist |	none |	Displays a list with the current top snapshots of your faction.
/f top setprice spawner [spawner type] [new price]|	beastfactions.top.changeprices |	Changes the price of a spawner of the selected type (automatic changes).
/f top setprice [block material] [new price]|	beastfactions.top.changeprices |	Changes the price of a block of the selected material (automatic changes).
/f warn [faction name]|	beastfactions.warn|	Warns a faction that has broken the rules.
/f warp gui |	none |	Shows you the warp gui of your faction
/f warp list|	none |	Displays a text list of your warps in chat.
/f warp create [warp name]|	none |	Creates a new warp at your actual location(every warp has a custom permission).
/f warp remove [warp name]|	none |	Removes a warp.
/f warp update [warp name]|	none |	Updates an existing warp.
/f role create [role name] [role prefix] [is default role (true/false)] [priority(number)]|	none |	Creates a new role.
/f role list|	none |	Displays a list with all roles and its permissions.
/f role remove [role name]|	none |	Removes a role.
/f role changeprefix [role name] [new prefix]|	none |	Changes the prefix of a role.
/f role set [player name] [role name]|	none |	Sets a role to a player.
/f role priority [role name] [new priority]|	FACTION OWNER ONLY|	Changes the priority of a role, a lower priority will make it a lower role.
/f owner|	none |	Displays a list with the names of the owners of the current claim.
/f owner add [player name]|	none |	Adds a player to the list of owners of the claim.
/f owner remove [player name]|	none |	Removes a player from the list of owners of the claim.
/f paypal [faction name]|	none |	Displays the paypal direction of the faction.
/f paypal set [paypal address]|	OWNER ONLY |	Changes the paypal address of your faction.
/f upgrades |	OWNER ONLY |	Opens the upgrades GUI!.
/f log |	OWNER ONLY |	Shows the log of what tha hell the players are doing in their faction!.






