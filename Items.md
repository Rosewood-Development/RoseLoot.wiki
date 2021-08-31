## Introduction
Items determine what things will drop from the loot tables, though it is not limited to only item drops.  Each type of item has its own special kind of syntax and parameters and will be listed below.

## Items
This is probably the most common type of item that you will be wanting to drop: actual items!  Making basic items is very simple, but you can do way more than that.  Below is the most simple example of how to drop an item.
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:villager'
pools:
  0:
    conditions: []
    entries:
      0:
        conditions: []
        items:
          0:
            type: item
            item: emerald
            amount: 1
```
Items have so many settings that they are going to be put onto a separate page which can be found [here](https://github.com/Rosewood-Development/RoseLoot/wiki/Item-Meta).

## Experience
Just as it says in the name, this will allow you to drop experience.  You can optionally drop bonus experience based on how much equipment the mob that was killed has.  To do this, create an `equipment-bonus` section with the value of `amount` to specify a fixed amount to add, or `min` and `max` for a range to add. 
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:skeleton'
pools:
  0:
    conditions: []
    entries:
      0:
        conditions: []
        items:
          0:
            type: experience
            amount: 5
            equipment-bonus:
              min: 1
              max: 3
```
You can replace `amount` with two values of `min` and `max` to instead drop a random amount of experience between those two numbers.

## Commands
You can drop commands for those more exotic actions you want to perform from loot tables.
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:villager'
pools:
  0:
    conditions: []
    entries:
      0:
        conditions: []
        items:
          0:
            type: command
            value: 'say %player% killed a villager at %x% %y% %z% in %world%!'
```
The valid placeholders for commands are as follows:
* `%player%` - The name of the player that caused the loot event.  If a player was not involved in the loot event and the command contains `%player%`, it will simply not be run.
* `%world%` - The world that the loot event happened in.
* `%x%`, `%y%`, and `%z%` - The x, y, and z coordinates that the loot event occurred at.

## Loot Tables
Yes, it is possible to run a loot table within another loot table.  If you're interested, the vanilla loot table for fishing uses nested loot tables like this.  You can find the vanilla loot table in RoseLoot's format in the default examples.
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:villager'
pools:
  0:
    conditions: []
    entries:
      0:
        conditions: []
        items:
          0:
            type: loot_table
            value: 'fishing/treasure'
```

## Explosions
Want to have some fun?  Cause an explosion!  You can configure the explosion power and whether or not the explosion damages blocks or creates fire.  The `fire` and `break-blocks` parameters are optional and will default to `false` and `true` respectively, while `power` indicates the strength of the explosion.
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:villager'
pools:
  0:
    conditions: []
    entries:
      0:
        conditions: []
        items:
          0:
            type: explosion
            power: 5
            fire: false
            break-blocks: true
```

## Sounds
Notify players of special loot being generated!  This item type is capable of playing sounds of any volume, pitch, category, and can even play custom sounds from resource packs!  You can find a list of valid sound values [here](https://www.digminecraft.com/lists/sound_list_pc.php).  `volume` and `pitch` will default to `1`, `category` will default to `master` (values can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/SoundCategory.html)), and `player-only` will default to `true` if not provided.
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:villager'
pools:
  0:
    conditions: []
    entries:
      0:
        conditions: []
        items:
          0:
            type: sound
            sound: 'entity.firework_rocket.twinkle'
            volume: 1.0
            pitch: 1.0
            player-only: true
```

## Economy
Want to reward players with money for killing mobs or mining blocks?  Supported economy types are currently `vault` and `playerpoints`.
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:villager'
pools:
  0:
    conditions: []
    entries:
      0:
        conditions: []
        items:
          0:
            type: economy
            economy: vault
            amount: 12.5
```
You can replace `amount` with two values of `min` and `max` to instead for a random amount of currency between those two numbers.