# Key
`mip:[enchantment_key]`

eg `mip:mending`

## Optionals

# Function
Available for each vanilla minecraft enchantment, Individual Enchantment Keys are binary checks to both of an item's `enchantments` and `stored_enchantments` item data components. If either has the specified enchantment at any level, it's a `1`. Otherwise, if both do not, it's a `0`.

## Optionals

### Active
`mip:[enchantment_name].active`
Active causes the predicate to only check an item's `enchantments` data component.

### Stored
`mip:[enchantment_name].stored`
Stored causes the predicate to only check an item's `stored_enchantments` data component.

### Level
`mip:[enchantment_name].level`
Level changes the predicate from a binary to a float. The predicate to check the enchantments' levels in both components and returns whichever has the highest level. The value is coerced between `0` and `1` by dividing by `1,000` (so `1` = `0.001`).

## Example Uses

A model which an enchanted book a special model, if it has mending, any level of bane of arthropods, or each level of knockback.
```
{
  "parent": "minecraft:item/handheld",
  "textures: { "layer0": "minecraft/item/enchanted_book},
  "overrides":[
    {
      predicate :{ "mip:mending": 1},
      model     :{ "minecraft:item/enchanted_books/mending"  }
    },
    {
      predicate :{ "mip:bane_of_arthropods": 1},
      model     :{ "minecraft:item/enchanted_books/worst_enchantment"  }
    },
    {
      predicate :{ "mip:knockback.level": 0.001},
      model     :{ "minecraft:item/enchanted_books/yeet"  }
    },
    {
      predicate :{ "mip:knockback.level": 0.002},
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
      predicate :{ "mip:mending": 1, "mip:unbreaking.level": 0.003},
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
      predicate :{ "mip:fortune.level": 0.003},
      model     :{ "minecraft:item/fortunate/diamond_pickaxe" }
    },
    {
      predicate :{ "mip:silk_touch": 1},
      model     :{ "minecraft:item/silky_smooth/diamond_pickaxe" }
    }
  ]
}
```

# Compatability
I ain't clever enough to figure how to make this work for non-vanilla enchantments. If you wanna add compatability for this or that, make a pull request.

