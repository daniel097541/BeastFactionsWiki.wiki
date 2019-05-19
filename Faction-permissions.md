## What are Faction Permissions?
Faction permissions allows faction owners and admins to manage the actions that players, roles and relations can do in their faction, for example you can allow allies flying in your faction with a permission!

## What are the main permissible actions?
Every action in a faction, building, breaking blocks, flying, kicking people etc..
To see in-game a list of the main permissions and their descriptions you can use the command:
`/f listpermissions`

## Adding a permission to a single player

Use this command to add to a player in your faction a certain permission:

- Add permission: `/f perm addtoplayer <relation_name> <permission>`
- Remove permission: `/f perm removefromplayer <relation_name> <permission>`


## Adding a permission to a role

By using this command you will add a permission to a role, and every player with that role will be able to do the action related to the permission, the command looks like this:

- Add permission: `/f perm addtorole <relation_name> <permission>`
- Remove permission: `/f perm removefromrole <relation_name> <permission>`

(Since roles are customizable, every faction will have a different list of roles)



## Adding a permission to a relation

With this command you will be able to add a permission to a relation, this means that any player from any faction that has that relation with your faction, will be able to do the action related to the permission in your faction´s land!


- Add permission: `/f perm addtorelation <relation_name> <permission>`
- Remove permission: `/f perm removefromrelation <relation_name> <permission>`


##Permissions GUI

To avoid using all the commands mentioned before, you may use this feature, a gui to manage permissions, it makes a way more simple the management.

- Command: `/f perms gui/menu`

Inside the gui you can find 3 buttons, every one is corresponding to another gui, for example roles gui
![](https://i.imgur.com/427sA0e.png)

When you click on it, it will open another gui, in this case, it will contain a button for every role that your faction has:

![](https://i.imgur.com/2Pt9dc3.png)

Then if you click over a role, it will open another gui, in this case, it will contain a item for each permission, permissions that the role doesnt have, appear in red, in other case the will appear in green.
To add/remove any permission, just click over it!

![](https://i.imgur.com/n764pv0.png)

