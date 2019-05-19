## What are customizable faction relations?
Unlimited and completly customizable relations! Are you tired of always the same relations with same names and characteristics? Just create a new one and let your players use it!

## What aspects are customizable? --> Spoiler: Everything
Here is an example of all the options that can be customized for the Ally relation (and every other)
```yaml
        Ally:
          has-chat-channel: true
          default-relation: false
          colour: '&d'
          requires-request: true
          cancel-fly-on-near-player: false
          settings:
            allow-teleport-in-land: false
            command-blacklist-mode: false
            blocked-commands-in-land: []
            command-whitelist-mode: false
            allowed-commands-in-land: []
            allow-pvp: false
            allow-build: false
            allow-block-break: false
          messages:
            deny-block-break-message: '&cYou cant break blocks in ally land!'
            deny-block-place-message: '&cYou cant place blocks in ally land!'
            deny-pvp-message: '&cYou cant hurt ally players!'
            deny-command-message: '&cYou cant use that command in ally land!'
          Chat-Mode-Settings:
            prefix: '&7[ {faction_name} &7]'
            sufix: '&7>'
            format-crafted: '{prefix} {relation_color}{player_name} {sufix} &e{message}'
```

## Creating a new relation

To create a new relation, just copy the code above and add it just bellow the latest relation in your config, then configure each setting as you want, the plugin will recognize and initialize it once you restart the server, and then you will have a new relation ready to be used!


## Chat mode settings

Each relation can have a chat mode, but you can make it without a chat mode just initialize the relation with the option:
`has-chat-channel: false`

# **Warning **

Never, i repeat, **NEVER** remove the own-faction-relation created by default



