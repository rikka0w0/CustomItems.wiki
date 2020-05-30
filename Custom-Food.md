Type tag: "foods"

Food shares commons field with normal items, please refer to [Normal Item](Custom-Item).

# Unique fields
1. `alwaysEdible`:
Defines if you can or can not eat the food item with a full hunger bar. Default value is "false".
1. `healAmount`:
How much hunger points does the food item give. This is also known as food points. For hunger point reference for standard food, refer to the [Minecraft wiki](https://minecraft.gamepedia.com/Hunger#Food_level_and_saturation_level_restoration) here. Default value is 1.
1. `isWolfFood`:
Can a wolf/dog eat this food. Default value is "false".
1. `saturationModifier`:
These configuration is a hidden value that increases when you consume foods. Your hungerbar will only start to increasing after you raise the saturation above 0. For further info, check [Minecraft wiki](https://minecraft.gamepedia.com/Hunger#Food_level_and_saturation_level_restoration) . Default value is 1.0.
1. `fastToEat`:
This food takes less time to be eaten. Default value is false.
1. `potionEffects`:
This gives food items the ability to have potion effects. Each food can have multiple potion effects applied to it. Example: Golden Apple, Raw Chicken and Zombie Flesh. Default is nothing.
## Potion Effect Properties:
1. `effect`:
There is a [list](https://minecraft.gamepedia.com/Status_effect) of buffs/debuffs possible and what they do.
1. `potionAmplifier`:
Slow II ... II is the amplifier. It makes the effect stronger Default value is 1.
1. `potionDuration`:
How many SECONDS the effect will last. Default is 20 SECONDS .
1. `potionEffectProbability`:
Value Range: (min: 0.0, max: 1.0) - The chance of the potion effect happening when eating the food. The default values is 1.0.

# Example
```
{
...
    "foods": [
        {
            "maxStackSize": 64,
            "textureName": "banana",
            "potionEffects": [
                {
                    "effect": "fire_resistance"
                },
                {
                    "effect": "jump_boost"
                }
            ],
            "name": "Fire Jumping Banana"
        }
    ],
...
}
```