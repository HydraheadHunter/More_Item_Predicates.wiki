# Key
`mip:stored_enchantments`

# Function
Enchantments is a binary predicate that checks whether an item's `stored_enchantments` data components contains any enchantments. If there are _any_ enchantments, the predicate is a `1`: if there are none, it's a `0`.

## Note
Enchantments should not be confused with [Enchantments](https://github.com/HydraheadHunter/More_item_Predicates/wiki/Enchantments), which checks an item's `enchantments` data component. 

To illustrate the difference between `enchantments` and `stored_enchantments`, attacking an entity with an `enchanted_book[enchantments={fire_aspect:1}]` would set the entity on fire, per `Fire Aspect II` while attacking with an `enchanted_book[stored_enchantments={fire_aspect:2}]` would not. Crosswise, the `stored_enchantments` book could be used in an anvil to add enchantments to items while the `enchantments` book could not.

### Example Uses
A model which gives an enchanted chanted book a special model if it has no stored enchantments.
```
{
  "parent": "minecraft:item/handheld",
  "textures: { "layer0": "minecraft/item/enchanted_book},
  "overrides":[
    {
      predicate :{ "mip:stored_enchantments": 0},
      model     :{ "minecraft:item/empty_magic_book"  }
    }
  ]
}
```