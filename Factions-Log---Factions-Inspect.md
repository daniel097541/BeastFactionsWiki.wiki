## Tha hell is that?

This feature is basically a log to spy the players that are in your faction, it will register almost everything they do, just like Block breaking, block placing, commands, interactions with entities and interactions with blocks, it will store the date, the player responsible of the action, the location where it took place and some extra info.

## How do i visualize this?

Simple, HasteBin, when you request the log of a player for instance, it will generate a hastebin document and send you the link just like this example:
![](https://i.imgur.com/cDGmq40.png)

## How do i use the command?

The command has something called "filters", with these filters you will be able to choose the right information that you want to visualize, here are the main filters:

- [x] Player filter: `` Filters by player, for example, /f log BrutalFiestas   will show you the logs of the player brutalfiestas!``

- [x] Action filter: `` Filters by action performed, there are multiple actions available and they are these: BLOCK_BREAK, BLOCK_PLACE, INTERACT, INTERACT_WITH_ENTITY, COMMAND, LOGIN, LOGOUT.  So if you use the command: /f log BrutalFiestas COMMAND    the log will display all the commands that the player has performed!``

- [x] Day filter: `` Filters by day in witch the action took place, it should be used like this:   DAY-year-month-day  So, if you write: /f log BrutalFiestas COMMAND DAY-2019-1-1  the log will show you all the commands performed by BrutalFiestas the 1 of january of 2019!  `` 


## Configuration 

This is the config file of the log:

``` yaml
Configuration:
  log-commands: true
  log-block-placing: true
  log-block-breaking: true
  log-interactions-with-blocks: true
Messages:
  block-placing-message: '&a{player_name} &eplaced block &7{block} &eat &7{location}
    &ewith date and time: &7{date_time}'
  block-breaking-message: '&a{player_name} &ebroke block &7{block} &eat &7{location}
    &ewith date and time: &7{date_time}'
  interaction-message: '&a{player_name} &einteracted with a &7{item} &eat &7{location}
    &ewith date and time: &7{date_time}'
  command-performed-message: '&a{player_name} &eperformed the command &7{command}
    &ewith date and time: &7{date_time}'
Log-Messages:
  block-placing-message: '{date_time} >> {player_name} placed block {block} at {location}'
  block-breaking-message: '{date_time} >> {player_name} broke block {block} at {location}'
  interaction-message: '{date_time} >> {player_name} interacted with a {item_in_hand}
    at {location}'
  command-performed-message: '{date_time} >> {player_name} performed the command {command}'
  log-in-message: '{date_time} >> {player_name} logged in at {location}'
  log-out-message: '{date_time} >> {player_name} logged out at {location}'
  interact-with-entity-message: '{date_time} >> {player_name} interacted with an entity
    of type: {entity_type} at location: {location}'

```


