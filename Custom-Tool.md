Type tag: "axes", "hoes", "pickaxes", "shovels" or "swords"

Armor shares commons field with normal items, please refer to [Normal Item](Custom-Item).

# Unique fields
1. `maxUses`:
How many times this item can be used. This is also known as durability. Default value is 59.
1. `enchantability`:
How easily will the tool be enchanted. For information on the standard tools enchantability, refer to the [Minecraft wiki](https://minecraft.gamepedia.com/Enchanting/Mechanics#Step_One_-_Applying_modifiers_to_the_enchantment_level). Default value is 15.
1. `harvestLevel`:
The level that a pickaxe can mine. The following link shows the equivalent numerical value for vanilla tools. ([Harvest level list](https://mcreator.net/wiki/harvest-level)). Default value is 0.
1. `efficiencyOnProperMaterial`:
How efficient a tool is on the proper material. It is also know as the Breaking Multiplier on [Minecraft wiki](https://minecraft.gamepedia.com/Breaking?cookieSetup=true#Speed). The Material Multiplier page will show you a relative number to Minecraft tools. Default value is 2.
1. `damageVsEntity`:
How much damage it inflicts on entities (zombies, chickens, other players) when used. Defaule value is 0.
1. `attackDamage`:
How much damage it inflicts on entities (zombies, chickens, other players) when used. Defaule value is 0. \
The actual damage of the item is the sum of `damageVsEntity` and `attackDamage`.
1. `attackSpeed`:
The speed of attack, defaule value is -2.4.
1. `repairMaterial`:
The material used to repair the armor. Example:
```
"repairMaterial": {
      "item": "minecraft:redstone"
}
```
```
"repairMaterial": {
      "tag": "forge:gems/diamond"
}
```
Refer to [Forge Ingredients](https://mcforge.readthedocs.io/en/latest/utilities/recipes/)
