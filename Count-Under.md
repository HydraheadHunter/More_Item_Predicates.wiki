# Key
`mip:count_under`

# Function
Count Underchecks how many items are in a stack fewer than that stack's maximum size. Similar to [Count](https://github.com/HydraheadHunter/More_item_Predicates/wiki/Count), it coerces the difference into a float between `0` and `1` by dividing by `10,000` (so, for a 64 stackable item, a stack of `63` would have a `count_under` value of `1` = `0.0001`).

Notably, however, any stack with the specified number of items, or more missing will be overridden; that is, count under applies to all stacks of the specified size or SMALLER.

### Example Uses
A model which gives cobblestone a special model when there isn't enough to activate an standard Impulse item sorter.
```{
  "parent": "minecraft:block/cobblestone",
  "overrides":[
    {
      predicate :{ "mip:count_under": 0.0023},
      model     :{ "minecraft:item/not_enough_cobble"  }
    }
  ]
}
