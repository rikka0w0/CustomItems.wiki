Type tag: "helmets", "chestplates", "leggings" or "boots"

Armor shares commons field with normal items, please refer to [Normal Item](Custom-Item).

# Unique fields
1. `armorTexture`:
Determines the armor texture. The texture file will be: `resourcepacks/customitems_resources/assets/customitems/textures/models/armor/<armorTexture>_layer_1.png` and `<armorTexture>_layer_2.png`. __This field is compulsory! Leaving this field unset will crash the game!__
1. `durability`:
How much it can take before breaking. Default value is 5.
1. `enchantability`:
How easily will the tool be enchanted. For information on the standard tools enchantability, refer to the [Minecraft wiki](https://minecraft.gamepedia.com/Enchanting/Mechanics#Step_One_-_Applying_modifiers_to_the_enchantment_level). Default value is 15.
1. `reduction`:
How much damage will be reduced when damaged. This is also know as Defence Points. For information on the standard armor damage reduction, refer to the [Minecraft wiki](https://minecraft.gamepedia.com/Enchanting/Mechanics#Step_One_-_Applying_modifiers_to_the_enchantment_level). Default value is 2.
1. `toughness`:
Only diamond armors have toughness. Default value is 0.
1. `equipSound`:
The sound played when equipped by the player. Default value is nothing. [List](https://mcforge.readthedocs.io/en/latest/effects/sounds/)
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

#Example
```
    "helmets": [
        {
            "name": "Dark Helmet",
            "armorTexture": "dark_armor",
            "durability": 1,
            "reduction": 1,
            "enchantability": 30
        }
    ],
    "chestplates": [
        {
            "name": "Dark Chestplate",
            "registryName": "dark_chestplate",
            "armorTexture": "dark_armor",
            "durability": 1,
            "reduction": 1,
            "enchantability": 30
        }
    ]
```