## What are customizable faction relations?
Unlimited and completly customizable relations! Are you tired of always the same relations with same names and characteristics? Just create a new one and let your players use it!

## What aspects are customizable? --> Spoiler: Everything
Here is an example of all the options that can be customized for the Enemy relation (and every other)
```
        Enemy:
          default-relation: true
          requires-request: false
          cancel-fly-on-near-player: true
          colour: '&c'
          settings:
            allow-teleport-in-land: false
            command-blacklist-mode: true
            blocked-commands-in-land:
            - etpa
            - tpa
            - tpahere
            - etpahere
            - tpyes
            - etpyes
            - tpaccept
            - etpaccept
            - etpno
            - tpno
            - tpdeny
            - etpdeny
            command-whitelist-mode: false
            allowed-commands-in-land:
            - home
            - spawn
            allow-pvp: true
            allow-build: false
            allow-block-break: false
          messages:
            deny-block-break-message: '&cYou cant break blocks in enemy land!'
            deny-block-place-message: '&cYou cant place blocks in enemy land!'
            deny-pvp-message: '&cYou cant hurt enemy players!'
            deny-command-message: '&cYou cant use that command in enemy land!'
```

## Creating a new role

Use this command to create a new role for your faction:

`/f role create <role_name> <prefix> <default(true/false)> <priority(number)>`

- Role name: `the name that Will identify the role to manage its permissions.`
- Role prefix: `the prefix of the role in the factions chat.`
- Default role: `if the users should adquire this role while they get into the faction, the value of this field has to be a boolean, true or false.`
- Priority: `the priority that the role Will have towards other roles, a role with a higher priority Will be more important than others with lower priority, for exanple a mod with permission to kick players wont be able to kick an admin.` 