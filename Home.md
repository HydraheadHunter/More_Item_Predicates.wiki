This mod adds more predicates for use in overriding item model .jsons, in order to enable more flexible texture packs.

The onus for this mods existance is I was tired on waiting for CIT Resewn to update to 1.21 so that I could have enchanted books render based on their stored effects, so I thought: I'd do it myself.

All predicates added by this mod can be used in texture packs identically to vanilla item predicates by adding them to the item model .json following the over-ride format
```
{
... 
whatever the default model
...

"overrides": [
    {
        "predicate" : { "more_item_predicates:example_predicate_1" : |value between 0 and 1|  },
        "model"     : "minecraft:item/example_model_1
    },
    {
        "predicate" : { "more_item_predicates:example_predicate_2" : |value between 0 and 1|  },
        "model"     : "minecraft:item/example_model_2
    },
    {
        "predicate" : 
        { 
             "more_item_predicates:example_and_predicate_1" : |value between 0 and 1|,
             "more_item_predicates:example_and_predicate_2" : |value between 0 and 1|
        },
        "model"     : "minecraft:item/example_model_and
    }
]
}
```

Overrides apply in order (each override overrides all overrides before it) so related predicates should be sorted in accending order. Any out of order predicates will always be overridden, as if not there. 

Using this mod effectively requires a basic understanding of how vanilla texture packs work.


