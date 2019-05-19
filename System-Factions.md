## What are customizable system factions?
In other plugins they are called warzone, safezone and wilderness, they are the factions that are created by default.

## What aspects are customizable? --> Spoiler: Everything
You can manipulate everything you want on them, even create new ones or remove the existing.
Here is a sample configuration of wilderness:

```yaml
      Wilderness:
        name: Wilderness
        color: '&2'
        is-factionless: true
        command-blacklist-mode: true
        command-blacklist:
        - yourblockedcommand
        command-whitelist-mode: false
        command-whitelist:
        - yourallowedcommand
        power-lost-at-death: true
        block-pvp: false
```




## Creating a new system faction

To create a new system faction, just copy the code above and add it just bellow the latest faction in your config, then configure each setting as you want, the plugin will recognize and initialize it once you restart the server, and then you will have a new system faction ready to be used!



# Warning

**YOU MUST HAVE ALWAYS A FACTION WITH THE OPTION: is-factionless: true**



