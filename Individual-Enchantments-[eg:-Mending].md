# Key
`mip:[enchantment_key]`

eg `mip:mending`

## Optionals

`mip:[enchantment_name].active`

`mip:[enchantment_name].stored`

# Function
Available for each vanilla minecraft enchantment, Individual Enchantments checks both of an item's `enchantments` and `stored_enchantments` item data components to see if either has the specified enchantment at or above the specified level. The enchantment level is coerced into a float between `0` and `1` by dividing by `1,000` (so, `Level 1` = `0.001`).

# Options
Each individual enchantment can be suffixed with `.active` or `.stored`. Doing so will cause the predicate to only check an item's `enchantments` or its' `stored_enchantments` respectively. While I don't believe this option will see much use, as items it'd differenciate between don't occur in normal vanilla gameplay, it was easy enough to add that I don't really care.

### Example Uses
```
A model which an enchanted book a special model, if it has mending, any level of bane of arthropods, or each level of knockback.
{
  "parent": "minecraft:item/handheld",
  "textures: { "layer0": "minecraft/item/enchanted_book},
  "overrides":[
    {
      predicate :{ "mip:mending": 0.001},
      model     :{ "minecraft:item/enchanted_books/mending"  }
    },
    {
      predicate :{ "mip:bane_of_arthropods": 0.001},
      model     :{ "minecraft:item/enchanted_books/worst_enchantment"  }
    },
    {
      predicate :{ "mip:knockback": 0.001},
      model     :{ "minecraft:item/enchanted_books/yeet"  }
    },
    {
      predicate :{ "mip:knockback": 0.002},
      model     :{ "minecraft:item/enchanted_books/yeet_harder"  }
    }
  ]
}
```
A model that gives an enchanted book a special model if it has both mending and unbreaking III.
```
{
  "parent": "minecraft:item/handheld",
  "textures: { "layer0": "minecraft/item/enchanted_book},
  "overrides":[
    {
      predicate :{ "mip:mending": 0.001, "mip:unbreaking": 0.003},
      model     :{ "minecraft:item/enchanted_books/mending_plus_unbreaking"  }
    }
  ]
}
```
A model that gives a diamond pick axe a special model if it has fortune III or if it has Silk Touch
```
{
  "parent": "minecraft:item/handheld",
  "textures: { "layer0": "minecraft/item/diamond_pickaxe},
  "overrides":[
    {
      predicate :{ "mip:fortune": 0.003},
      model     :{ "minecraft:item/fortunate/diamond_pickaxe" }
    },
    {
      predicate :{ "mip:silk_touch": 0.001},
      model     :{ "minecraft:item/silky_smooth/diamond_pickaxe" }
    }
  ]
}
```

# Compatability
I ain't clever enough to figure how to make this work for non-vanilla enchantments. If you wanna add compatability for this or that, make a pull request.

