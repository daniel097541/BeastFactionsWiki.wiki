
## What are faction upgrades?
This is a system to give factions a little boost and a reason to earn money and take advantage over other factions!

## Main upgrades
This is a list of the main upgrades available in the plugin!

- Crop growth: `Makes the crops in your faction grow faster!.`

- Spawner upgrade: `Makes the spawners in your faction spawn mobs faster and in a higher amount!.`

- Experience upgrade: `When mobs/players die in your land, they drop more experience!.`

- Extra members upgrade: `Allows your faction to recruit more members and become bigger!.`

- Extra power upgrade: `This feature allows players to have more power than they´d normally have!.`

- Extra warps: `Allows your faction to create more warps!.`

- Damage increase: `This feature will increase the damage that you give to other players and mobs when they are in your land!.`

- Damage decrease: `This feature will decrease the damage that you receive from other players and mobs when you are in your land!.`


## Configuration

This is the content of the config file of faction upgrades:

``` yaml

Upgrades:
  Crops-Upgrade:
    enabled: true
    Costs:
      level-1: 10000
      level-2: 20000
      level-3: 30000
      level-4: 40000
    Multiplier:
      level-1: 2
      level-2: 3
      level-3: 4
      level-4: 5
    message-level-up: '&dyour faction has now level &7{level} &dof crops upgrade!'
  Spawners-Upgrade:
    enabled: true
    Costs:
      level-1: 40000
      level-2: 50000
      level-3: 60000
      level-4: 70000
    Multiplier:
      level-1: 2
      level-2: 3
      level-3: 5
      level-4: 7
    message-level-up: '&dyour faction has now level &7{level} &dof spawners upgrade!'
  Exp-Upgrade:
    enabled: true
    Costs:
      level-1: 10000
      level-2: 20000
      level-3: 30000
      level-4: 40000
    Multiplier:
      level-1: 2
      level-2: 3
      level-3: 4
      level-4: 5
    message-level-up: '&dyour faction has now level &7{level} &dof exp upgrade!'
  Powerboost-Upgrade:
    enabled: true
    Costs:
      level-1: 10000
      level-2: 20000
      level-3: 30000
      level-4: 40000
    Multiplier:
      level-1: 10
      level-2: 20
      level-3: 30
      level-4: 40
    message-level-up: '&dyour faction has now level &7{level} &dof powerboost upgrade!'
  Extra-Members-Upgrade:
    enabled: true
    Costs:
      level-1: 10000
      level-2: 20000
      level-3: 30000
      level-4: 40000
    Multiplier:
      level-1: 10
      level-2: 20
      level-3: 30
      level-4: 40
    message-level-up: '&dyour faction has now level &7{level} &dof extra members upgrade!'
  Damage-Decrease-Upgrade:
    enabled: true
    Costs:
      level-1: 10000
      level-2: 20000
      level-3: 30000
      level-4: 40000
    Multiplier:
      level-1: 0.5
      level-2: 0.7
      level-3: 0.8
      level-4: 0.9
    message-level-up: '&dyour faction has now level &7{level} &dof damage decrease
      upgrade!'
  Damage-Increase-Upgrade:
    enabled: true
    Costs:
      level-1: 10000
      level-2: 20000
      level-3: 30000
      level-4: 40000
    Multiplier:
      level-1: 0.1
      level-2: 0.2
      level-3: 0.3
      level-4: 0.4
    message-level-up: '&dyour faction has now level &7{level} &dof damage increase
      upgrade!'
  Extra-Warps-Upgrade:
    enabled: true
    Costs:
      level-1: 10000
      level-2: 20000
      level-3: 30000
      level-4: 40000
    Multiplier:
      level-1: 2
      level-2: 3
      level-3: 5
      level-4: 7
    message-level-up: '&dyour faction has now level &7{level} &dof extra warps upgrade!'
Messages:
  max-level-reached: '&eMax level reached!'
  not-enough-money: '&cNot enough money!'
  upgrade-disabled: '&cUpgrade is disabled by an admin!'


```





