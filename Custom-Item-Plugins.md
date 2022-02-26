## Introduction
Are you using a custom items plugin and want to drop some custom items?  If so, this is the place for you.  Custom items support the same parameters as [Items](https://github.com/Rosewood-Development/RoseLoot/wiki/Items#items).  You can find examples of how to drop items from these plugins below.

The following custom item plugins are currently supported:
* [EcoItems](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#ecoitems)
* [MMOItems](https://github.com/Rosewood-Development/RoseLoot/wiki/Custom-Item-Plugins#mmoitems)

## EcoItems
The `item` field supports any item ID that EcoItems normally would.  The general format for items created by EcoItems is `ecoitems:item_id`. 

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
            plugin: ecoitems
            item: 'ecoitems:enchanted_ender_eye'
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
