## What tha hell is ASYNC Factions Top?

* **Common people explaination:** 

Basically its like a normal factions top but on steroids.

* **Technical explaination:** 

Its a multithreaded version of the top, after a long time thinking for a solution for that crappy and slow in calculations synced tops out there, i found that using all the power of the cpu would be nice, the main idea is making calculations in top position, and sorting with parallel streams running in other threads and not in the main one. 
**Divide and conquer!** The top saves each faction progress on every small change, and stores the useful info for the top in the file system of the plugin (yaml or mysql), for instance: when a player places a spawner in his faction, the top saves that spawner info (location) and updates the top, resulting on a continuous and automatic sorting of the top on every change, same thing happens on claim/unclaim etc.

But.. Bukkit api cant be accessed in a different thread! 
Yeah thats right but thats why the plugin saves the relevant information of the top entities, only the small and light tasks are made in the main server thread.


## Commands

* See the top: `/f top <page>`
* See the top details of a faction: `/f top <faction_name>`
* Open the top in a gui: `/f top gui/menu`
* Set the value of a spawner: `/f top setvalue spawner <spawner_type> <value>`
* Set the value of a block: `/f top setvalue <block_name> <value>`


## Epic spawners compatibility

Yeah, stacked spawners will be counted in the top! Now you will be able to use epicspawners in a factions server with a nice and real top!


## WildStacker Compatible!

Just install [wildstacker](https://www.spigotmc.org/resources/%E2%AD%90%EF%B8%8F-wildstacker-%E2%AD%90%EF%B8%8F-stack-mobs-items-blocks-spawners-with-hopper-support.60648/)and beastfactions and everything will run just like if the spawners werent stacked!!!

# Top GUI

Just like the chat top but in a fancy gui!

![](https://i.imgur.com/N6V29qp.png)

![](https://i.imgur.com/JMfEgFT.png)


# Top Progress

**What is that?**

![](https://i.imgur.com/YhusJmI.jpg)


A feature to save and visualize how your faction is progressing in top with customizable intervals for autosaving the top every day!

After someone really insistent asked me to add this feature (JesusX0 - JNBusiness LTD#3844) i implemented it.
With it you will be able to see your faction´s top progress during the days, it stores an snapshot of the top in a certain moment.


### Commands
* See a snapshot of your top: `/f top progress <record_index>`
* See available snapshots: `/f top progress recordlist`
* Save the top progress for all factions (admin only): `/f top progress save`

### Config
```yaml
Configuration:
  Factions-Top:
    Settings:
      save-progress-every: 1
      time-unit: d
      time-units-list: 'List of time units: w -> weeks, d -> days, h-> hours, m ->
        minutes'
      count-players-money: true
      last-save-in-ms: 1558211488540  ## dont change this
FTop-Entities:
  Spawners-Values:
    CREEPER: 400000
    SKELETON: 10000
    SPIDER: 10000
    GIANT: 0
    ZOMBIE: 10000
    SLIME: 0
    GHAST: 0
    PIG_ZOMBIE: 500000
    ENDERMAN: 400000
    CAVE_SPIDER: 0
    SILVERFISH: 0
    BLAZE: 350000
    MAGMA_CUBE: 0
    ENDER_DRAGON: 0
    WITHER: 0
    BAT: 0
    WITCH: 0
    ENDERMITE: 0
    GUARDIAN: 0
    PIG: 1000
    SHEEP: 0
    COW: 1000
    CHICKEN: 0
    SQUID: 0
    WOLF: 0
    MUSHROOM_COW: 0
    SNOWMAN: 0
    OCELOT: 0
    IRON_GOLEM: 1000000
    HORSE: 0
    RABBIT: 0
    VILLAGER: 2000000
  Blocks-Values:
    GOLD_BLOCK: 1000
    CHEST: 100
    DIAMOND_BLOCK: 2000
    BEACON: 10000
    TRAPPED_CHEST: 100
    HOPPER: 20000

```


