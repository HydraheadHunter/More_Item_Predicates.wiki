# Key
`mip:enchantments`

# Function
Enchantments is a binary predicate that checks whether an item's `enchantments` data components contains any enchantments. If there are _any_ enchantments, the predicate is a `1`: if there are none, it's a `0`.

## Note
Enchantments should not be confused with [Stored Enchantments](https://github.com/HydraheadHunter/More_item_Predicates/wiki/Stored-Enchantments), which checks an item's `stored_enchantments` data component. 

To illustrate the difference between `enchantments` and `stored_enchantments`, attacking an entity with an `enchanted_book[enchantments={fire_aspect:1}]` would set the entity on fire, per `Fire Aspect II` while attacking with an `enchanted_book[stored_enchantments={fire_aspect:2}]` would not. Crosswise, the `stored_enchantments` book could be used in an anvil to add enchantments to items while the `enchantments` book could not.

### Example Uses
A model which gives a stick a special model if it has been enchanted.
```
{
  "parent": "minecraft:item/handheld",
  "textures: { "layer0": "minecraft/item/stick},
  "overrides":[
    {
      predicate :{ "mip:enchantments": 1},
      model     :{ "minecraft:item/magic_stick"  }
    }
  ]
}
```
A model which gives a diamond sword a special model if it has not been enchanted.
```
{
  "parent": "minecraft:item/handheld",
  "textures: { "layer0": "minecraft/item/diamond_sword},
  "overrides":[
    {
      predicate :{ "mip:enchantments": 0},
      model     :{ "minecraft:item/magic_stick"  }
    }
  ]
}
```