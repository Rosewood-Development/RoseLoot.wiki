> [!NOTE]  
> This wiki is no longer maintained. Please visit https://wiki.rosewooddev.io/RoseLoot/

## Introduction
Are you using a custom items plugin and want to drop some custom items?  If so, this is the place for you.  Custom items support the same parameters as [Items](https://github.com/Rosewood-Development/RoseLoot/wiki/Items#items).  If you would like direct support for another custom items plugin, please request it in our Discord server.  You can find examples of how to drop items from these plugins below.

The following custom item plugins are currently supported (Click the name to jump to the wiki section):
* [CustomItems/ItemBridge](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#customitemsitembridge) ([Link](https://www.spigotmc.org/resources/63848/)/[Link](https://www.spigotmc.org/resources/77080/))
* [ItemEdit](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#itemedit) ([Link](https://www.spigotmc.org/resources/40993/))
* [ItemsXL](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#itemsxl) ([Link](https://www.spigotmc.org/resources/14472/))
* [UberItems](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#uberitems) ([Link](https://spigotmc.org/resources/64923/))
* [ItemsAdder](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#itemsadder) ([Link](https://www.spigotmc.org/resources/73355/))
* [MythicMobs](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#mythicmobs) ([Link](https://www.spigotmc.org/resources/5702/))
* [MMOItems](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#mmoitems) ([Link](https://www.spigotmc.org/resources/39267/))
* [Knokko's CustomItems](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#knokkos-customitems) ([Link](https://www.spigotmc.org/resources/88182/))
* [Oraxen](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#oraxen) ([Link](https://www.spigotmc.org/resources/72448/))
* [ExecutableItems](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#executableitems) ([Link](https://www.spigotmc.org/resources/77578/))
* [ExecutableBlocks](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#executableblocks) ([Link](https://www.spigotmc.org/resources/93406/))
* [Eco](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#eco) ([Link](https://github.com/Auxilor/eco))
* [Slimefun](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#slimefun) ([Link](https://github.com/Slimefun/Slimefun4))
* [CustomCrafting](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#customcrafting) ([Link](https://www.spigotmc.org/resources/55883/))
* [CustomFishing](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#customfishing) ([Link](https://polymart.org/resource/customfishing.2723))
* [AdvancedItems](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#advanceditems) ([Link](https://www.spigotmc.org/resources/110438/))
* [zEssentials](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#zessentials) ([Link](https://www.spigotmc.org/resources/118014/))
* [zItems](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#zitems) ([Link](https://www.spigotmc.org/resources/118638/))
* [Nexo](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#nexo) ([Link](https://polymart.org/resource/nexo.6901))

## CustomItems/ItemBridge
If you wish to drop items from the CustomItems plugin, you must also have [ItemBridge](https://www.spigotmc.org/resources/77080/) installed.  To drop an item from CustomItems, prefix the item ID with `cui:`.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: itembridge
            item: 'cui:emeraldHoe'
            amount: 1
```

## ItemEdit
Use the item ID that is saved in server storage.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: itemedit
            item: 'youritem'
            amount: 1
```

## ItemsXL
The item ID will be the .yml file name of the item.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: itemsxl
            item: 'your_item'
            amount: 1
```

## UberItems
The item ID will be the ID of the UberItem or UberMaterial as defined in the plugin or addon.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: uberitems
            item: 'your_item'
            amount: 1
```

## ItemsAdder
Simply use the item ID as defined in the ItemsAdder configs.  Some item IDs may require a prefix if they are added by an expansion.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: itemsadder
            item: 'ruby_ore'
            amount: 1
```

## MythicMobs
Simply use the item name as defined in the MythicMob item configs.

```yaml
type: ENTITY
overwrite-existing: items
conditions:
  - 'entity-type:villager'
pools:
  0:
    conditions: []
    rolls: 1
    bonus-rolls: 0
    entries:
      0:
        conditions: []
        items:
          0:
            type: custom_item
            plugin: mythicmobs
            item: 'SkeletonKingSword'
            amount: 1
```

## MMOItems
The `item` field must contain a `:` which separates the item type and the item ID.  This field is case-sensitive, meaning it must match the item type and item ID exactly how it is in the MMOItems configs.

```yaml
type: ENTITY
overwrite-existing: items
conditions:
  - 'entity-type:villager'
pools:
  0:
    conditions: []
    rolls: 1
    bonus-rolls: 0
    entries:
      0:
        conditions: []
        items:
          0:
            type: custom_item
            plugin: mmoitems
            item: 'BOW:MARKING_BOW'
            amount: 1
```

## Knokko's CustomItems
The item ID will be the name of the item you defined in the editor.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: knokkocustomitems
            item: 'your_item'
            amount: 1
```

## Oraxen
The item ID will be the name of the item in the .yml file.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: oraxen
            item: 'bedrock_pickaxe'
            amount: 1
```

## ExecutableItems
Simply use the item ID as defined in the ExecutableItems configs.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: executableitems
            item: 'world_teleporter'
            amount: 1
```

## ExecutableBlocks
Simply use the block ID as defined in the ExecutableBlocks configs.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: executableblocks
            item: 'Free_Test'
            amount: 1
```

## Eco
The `item` field supports any item ID that Eco normally would.  Examples for Eco-supported plugins include `ecoitems:enchanted_ender_eye`, `ecoarmor:shard_angelic`, and `ecobosses:steel_golem_spawn_egg`.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: eco
            item: 'ecoitems:enchanted_ender_eye'
            amount: 1
```

## Slimefun
Use the item ID as defined by Slimefun or an addon.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: slimefun
            item: 'fortune_cookie'
            amount: 1
```

## CustomCrafting
Use the namespaced key formatted like `PluginName:folder/itemID`.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: customcrafting
            item: 'customcrafting:customcrafting/recipe_book'
            amount: 1
```

## CustomFishing
The item format goes as follows: `category:name`.  Available categories include `bait`, `hook`, `item`, `rod`, and `util`.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: customfishing
            item: 'bait:worm_bait'
            amount: 1
```

## AdvancedItems
Use the item ID as defined by the config files.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: advanceditems
            item: 'emerald_scythe'
            amount: 1
```

## zEssentials
Use the item ID as defined by the config files.

```yaml
type: ENTITY
overwrite-existing: none
conditions:
  - 'entity-type:iron_golem'
  - 'spawn-reason:spawner'
pools:
  0:
    conditions: []
    entries:
      0:
        conditions: []
        items:
          0:
            type: custom_item
            plugin: zessentials
            item: 'ancient_poppy'
            amount:
              min: 1
              max: 2
            enchantment-bonus:
              enchantment: looting
              bonus-per-level:
                min: 0
                max: 1
```

## zItems
Use the item ID as defined by the config files.

```yaml
type: ENTITY
overwrite-existing: none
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
            type: custom_item
            plugin: zitems
            item: 'shiny_emerald'
            amount: 1
```

## Nexo
The item ID will be the name of the item in the .yml file.

```yaml
type: ENTITY
overwrite-existing: items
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
            type: custom_item
            plugin: nexo
            item: 'sapphire_pickaxe'
            amount: 1
```