## Introduction
Are you using another plugin and want to check for specific conditions using them?  If so, this is the place for you.  We support checking for certain conditions from select plugins.  These conditions should be formatted in the same way as your other conditions.  If you would like direct support for another plugin, please request it in our Discord server.  You can find examples of the conditions from these plugins below.

## Custom Items Plugin Compatibility
| Plugin | Condition | Example |
| --- | --- | --- |
| [CustomItems](https://www.spigotmc.org/resources/77578/)/[ItemBridge](https://www.spigotmc.org/resources/77080/) | `itembridge-type` | `itembridge-type:cui:emeraldHoe` |
| [ItemsXL](https://www.spigotmc.org/resources/14472/) | `itemsxl-type` | `itemsxl-type:your_item` |
| [ItemsAdder](https://www.spigotmc.org/resources/73355/) | `itemsadder-type` | `itemsadder-type:ruby_ore` |
| [MMOItems](https://www.spigotmc.org/resources/39267/) | `mmoitems-type` | `mmoitems-type:BOW:MARKING_BOW` |
| [Knokko's CustomItems](https://www.spigotmc.org/resources/88182/) | `knokkocustomitems-type` | `knokkocustomitems-type:your_item` |
| [Oraxen](https://www.spigotmc.org/resources/72448/) | `oraxen-type` | `oraxen-type:bedrock_pickaxe` |
| [ExecutableItems](https://www.spigotmc.org/resources/63848/) | `executableitems-type` | `executableitems-type:world_teleporter` |
| [EcoItems](https://www.spigotmc.org/resources/94601/) | `ecoitems-type` | `ecoitems-type:ecoitems:enchanted_ender_eye` |
| [SlimeFun](https://github.com/Slimefun/Slimefun4) | `slimefun-type` | `slimefun-type:fortune_cookie` |

## Other Plugin Compatibility Values
| Plugin | Condition | Description | Types | Values | Example |
| --- | --- | --- | --- | --- | --- |
| [RoseStacker](https://www.spigotmc.org/resources/82729/) | `rosestacker-stacked-entity` | Allows checking if an entity is stacked. | ENTITY | Mob is in a stack | `rosestacker-stacked-entity` |
| [MythicMobs](https://www.spigotmc.org/resources/5702/) | `mythicmobs-type` | Allows checking for a MythicMob type.  You will need to set `PreventOtherDrops: false` for the MythicMob type to get the RoseLoot drops to appear properly.  You can prevent the drops by setting `overwrite-existing: items` in the loot table. | ENTITY | A MythicMob type | `mythicmobs-type:SkeletonKing` |
| [EcoBosses](https://www.spigotmc.org/resources/86576/) | `ecobosses-type` | Allows checking for an EcoBosses type. | ENTITY | An EcoBosses type | `ecobosses-type:steel_golem` |
| [RealisticSeasons](https://www.spigotmc.org/resources/93275/) | `realisticseasons-season` | Allows checking if it's a current season in the looted world | ANY | A season type | `realisticseasons-season:winter` |
|  | `realisticseasons-event` | Allows checking if an event is active in the looted world | ANY | An event type | `realisticseasons-event:easter` |
