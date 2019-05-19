## What are Faction Permissions?
Faction permissions allows faction owners and admins to manage the actions that players, roles and relations can do in their faction, for example you can allow allies flying in your faction with a permission!

## What are the main permissible actions?
Every action in a faction, building, breaking blocks, flying, kicking people etc..
To see in-game a list of the main permissions and their descriptions you can use the command:
`/f listpermissions`

## Creating a new role

Use this command to create a new role for your faction:

`/f role create <role_name> <prefix> <default(true/false)> <priority(number)>`

- Role name: `the name that Will identify the role to manage its permissions.`
- Role prefix: `the prefix of the role in the factions chat.`
- Default role: `if the users should adquire this role while they get into the faction, the value of this field has to be a boolean, true or false.`
- Priority: `the priority that the role Will have towards other roles, a role with a higher priority Will be more important than others with lower priority, for exanple a mod with permission to kick players wont be able to kick an admin.` 
