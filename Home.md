More Item Predicates is a client-side mode which adds more predicates for item model .jsons to use in overrides, allowing for texture packs to use a wider array of features.

The onus for this mods existance is I was tired on waiting for CIT Resewn to update to 1.21 so that I could have enchanted books render based on their stored effects, and enchanted picks their enchantments, so I thought: I'll do it myself.

All predicates added by this mod can be used as overrides in a texture pack's item .json models, identically to vanilla item predicates by adding them to the item model .json following the over-ride format.
```
{
... 
whatever the default model
...

"overrides": [
    {
        "predicate" : { "mip:example_predicate_1" : |value between 0 and 1|  },
        "model"     : "minecraft:item/example_model_1
    },
    {
        "predicate" : { "mip:example_predicate_2" : |value between 0 and 1|  },
        "model"     : "minecraft:item/example_model_2
    },
    {
        "predicate" : 
        { 
             "mip:example_and_predicate_1" : |value between 0 and 1|,
             "mip:example_and_predicate_2" : |value between 0 and 1|
        },
        "model"     : "minecraft:item/example_model_and
    }
]
}
```

Overrides apply in order (each override overrides all overrides before it) so related predicates should be sorted in accending order. Any out of order predicates will always be overridden, as if not there. 

Using this mod effectively requires a basic understanding of how vanilla texture packs work.


