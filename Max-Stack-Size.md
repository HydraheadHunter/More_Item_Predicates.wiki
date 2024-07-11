# Key
`mip:max_stack_size`

# Function
Max Stack Size checks the item data component `max_stack_size`. It functions identically [Count](https://github.com/HydraheadHunter/More_item_Predicates/wiki/Count), coercing that value to be between `0` and `1` by deviding by `10,000`.

#Example Uses
```
A model which gives ender pearls a special model if they can stack to more than 16.
{
  "parent": "minecraft:item/handheld",
  "textures: { "layer0": "minecraft/item/ender_pearl},
  "overrides":[
    {
      predicate :{ "mip:count": 0.00017 },
      model     :{ "minecraft:item/more_ender_pearls" }
    }
  ]
}
```