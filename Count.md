# Predicate
`more_item_predicates:count`

# Function
Count checks how many items are in a stack. The stack's item count is coerced into a float between `0` and `1` y dividing it by `10,000` (so `1` = `0.00001`).

Any stack with the specified number of items, or more, in it will have its' model over-ridden.

### Example uses

A model which gives sugarcane a special model when there is just one or two of in the stack.
```
{
  "parent": "minecraft:item/handheld",
  "textures: { "layer0": "minecraft/item/sugar_cane},
  "overrides":[
    {
      predicate :{ "more_item_predicates:count": .00001},
      model     :{ "minecraft:item/single_sugar_cane"  }
    },
    {
      predicate :{ "more_item_predicates:count": .00002},
      model     :{ "minecraft:item/double_sugarcane"   }
    },
    {
      predicate :{ "more_item_prediactes:count": .00003},
      model     :{ "minecraft:item/default_sugarcane"  }
    }
  ]
}
```