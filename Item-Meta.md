## Introduction
This is a continuation of the items section, please read that first if you haven't. 

## Normal Meta
These values will apply to every item that can be dropped.
| Value Name | Type | Description |
| --- | --- | --- |
| `amount` | Positive whole number | The amount of items that will drop, a fixed value.  Should not be included if `min` and `max` are used. |
| `min` and `max` | Positive whole number | The amount of items that will drop, randomized between the given range.  Must include both values.  Should not be included if `amount` is used. |
| `display-name` | Text | The name of the item, supports color codes. |
| `lore` | List of text | The lore of the item, supports color codes and multiple values. |
| `custom-model-data` | Whole number | The custom model data of an item.  Used for resource packs.  If you don't know what this is, you probably don't need it. |
| `unbreakable` | `true` or `false` | Whether or not the item can take damage.  Mainly only applies to items that can take damage. |
| `repair-cost` | Positive whole number | The cost in levels of the next repair in an anvil.  Mainly only applies to items that can be repaired. |
| `durability` | A whole number or percentage | The durability of the item.  Mainly only applies to items that have durability.  Should not be included if `min-durability` and `max-durability` are used. |
| `min-durability` and `max-durability` | A whole number or percentage | Same as `durability`, must include both values.  Should not be included if `durability` is used. |
| `hide-flags` | List of [ItemFlag](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) | Allows hiding certain text in the item description. |
| `copy-block-state` | `true` or `false` | Only applies to loot tables of type `BLOCK`.  Allows copying the tile entity state of the block that was broken into the item. |
| `copy-block-data` | `true` or `false` | Only applies to loot tables of type `BLOCK`.  Allows copying the block data of the block that was broken into the item. |

#### Random Enchantments
An item can have random enchantments applied.  The following is an example.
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
            item: diamond_sword
            amount: 1
            randomly-enchant:
              level: 30
              treasure: true
              uncapped: false
```
The `level` value is the enchantment table equivalent of the enchantments that will be put onto the item.  `treasure` determines if enchantments such as `mending` can be applied to the item.  `uncapped` is a for-fun value that allows the enchantments to exceed the vanilla limits of the enchantment table.

#### Enchantments
If you don't want random enchantments, you can specify the exact enchantments you want instead.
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
            item: diamond_sword
            amount: 1
            enchantments:
              sharpness: 5
              looting: 3
```
You can find a list of all enchantments [here](https://www.digminecraft.com/lists/enchantment_list_pc.php).

#### Attribute Modifiers
If you want to make your the dropped items do some crazy stuff, you can add attribute modifiers to them.  This is a fairly complex feature, so just be warned.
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
            item: diamond_sword
            amount: 1
            attributes:
              0:
                name: 'generic.max_health'
                amount: 20
                operation: add_number
                slot: hand
```
As you can see you are able to add multiple attribute modifiers.  To add more, just add another number entry.  `name` is the name of the attribute, valid names can be found [here](https://minecraft.fandom.com/wiki/Attribute).  `amount` is the value of the attribute.  In the case of `generic.max_health` here, it is the amount of health to increase by.  The value of `20` means 20 health which is 10 additional hearts.  `operation` is a bit complicated to understand.  The valid values are `add_number`, `add_scalar`, and `multiply_scalar_1`.  `add_number` will add to the existing value.  `add_scalar` will multiply all other modifiers by the amount.  `multiply_scalar_1` will add the base value multiplied by the amount specified. 

## Axolotl Bucket Meta
Applicable to `axolotl_bucket` items.  The additional values are `variant` which is an [Axolotl Variant](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Axolotl.Variant.html) and `copy-looted` which is `true` or `false`.  If `copy-looted` is true and the loot table type is `ENTITY` and the killed entity was an axolotl, the axolotl type will be copied into the bucket. 
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:axolotl'
pools:
  0:
    entries:
      0:
        items:
          0:
            type: item
            item: axolotl_bucket
            amount: 1
            variant: blue
            copy-looted: false
```

## Banner Meta
Applicable to all `banner` items.  You may specify a list of patterns and provide the `color` and `pattern` (type) for each pattern.  Valid colors can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) and valid pattern types can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/banner/PatternType.html).
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:pig'
pools:
  0:
    entries:
      0:
        items:
          0:
            type: item
            item: white_banner
            amount: 1
            patterns:
              0:
                color: red
                pattern: rhombus_middle
              1:
                color: blue
                pattern: flower
```

## Written Book Meta
Applicable to `writable_book` items.  You may specify the book `title`, `author`, `pages` (page content), and `generation` (how the book was created).  `title` and `author` are both text values that do not support color codes, `pages` is a text list that supports color codes, and `generation` values can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/meta/BookMeta.Generation.html).
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:pig'
pools:
  0:
    entries:
      0:
        items:
          0:
            type: item
            item: written_book
            amount: 1
            title: 'Book of Mysteries'
            author: 'A Lost Soul'
            pages:
              - '<r:0.5>The first page with super magical rainbow colored text!'
              - 'The boring second page with default colored text.'
            generation: tattered
```

## Enchantment Storage Meta
Applicable to `enchanted_book` items.  Functions identically to [applying enchantments to a normal item](https://github.com/Rosewood-Development/RoseLoot/wiki/Item-Meta#random-enchantments), except they will be added as enchantments stored in the enchanted book instead.  

## Firework Effect Meta
Applicable to `firework_star` items.  This is not for the actual firework items, just for the star.  `flicker` can be `true` or `false` and determines if the firework will flicker.  `trail` can be `true` or `false` and determines if the firework particles will leave a trail behind them.  `type` determines the shape of the firework, valid types can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/FireworkEffect.Type.html).  `colors` is a list of colors that the particles will be and can contain color names or hex codes.  `fade-colors` functions the same as `colors` except will be the color the particles fade to over their lifetime.  A list of valid firework color names can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Color.html).
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:pig'
pools:
  0:
    entries:
      0:
        items:
          0:
            type: item
            item: firework_star
            amount: 1
            flicker: true
            trail: true
            type: large_ball
            colors:
              - '#FF00FF'
              - 'orange'
            fade-colors:
              - 'red'
              - '#00FFFF'
```

## Firework Meta
Applicable to `firework_rocket` items.  Determines what power and effects a firework rocket will have.  The `power` value will determine how far up the firework flies, the normal craftable range is between 1 and 3, though higher values can be used.  The `firework-effects` section functions identically to how it does in [Firework Effect Meta](https://github.com/Rosewood-Development/RoseLoot/wiki/Item-Meta#firework-effect-meta), but is provided as a list instead.
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:pig'
pools:
  0:
    entries:
      0:
        items:
          0:
            type: item
            item: firework_rocket
            amount: 1
            power: 2
            firework-effects:
              0:
                flicker: true
                trail: true
                type: large_ball
                colors:
                  - '#FF00FF'
                  - 'orange'
                fade-colors:
                  - 'red'
                  - '#00FFFF'
```

## Knowledge Book Meta
Applicable to `knowledge_book` items.  Allows you to configure what recipes a knowledge book will unlock when used.  You may provide a `recipes` list using the [internal recipe IDs](https://mcreator.net/wiki/list-vanilla-recipe-registry-names), or may leave the value off entirely.  If no `recipes` list is provided, the knowledge book will unlock all recipes. 
```yaml
type: ENTITY
overwrite-existing: false
conditions:
  - 'entity-type:pig'
pools:
  0:
    entries:
      0:
        items:
          0:
            type: item
            item: knowledge_book
            amount: 1
            recipes:
              - 'beacon'
              - 'bone_meal_from_bone_block'
              - 'white_dye_from_lily_of_the_valley'
```