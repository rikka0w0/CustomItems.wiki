The definition files are Json files which describes the characterestics of the blocks and items being added to the game. These files should be placed into `.minecraft/config/customitems/`. During the startup, the folder is scanned and all json files are loaded.

Each definition json file should have the follwing format:
```
{
     "type1": [
          "instance1": {
               properties of instance1
          },
          "instance2": {
               properties of instance2
          },
          ...
     ],
     "type2": [
          intances of type2
     ]
     ...
}
```
Where "type?" can be ["creativeTabs"](Custom-ItemGroup)(ItemGroups, used to be called Creative Tabs), ["blocks"](Custom-Block), ["items"](Custom-Item), ["foods"](Custom-Food), ["helmets", "chestplates", "leggings", "boots"](Custom-Armor), ["axes", "hoes", "pickaxes", "shovels", "swords"](Custom-Tool).

#Example
```
{
    "items": [
        {
            "maxStackSize": 16,
            "textureName": "coin2",
            "name": "Coin"            
        }
    ],
    "foods": [
        {
            "maxStackSize": 16,
            "textureName": "banana",
            "potionEffects": [
                {
                    "effect": "fire_resistance",
                    "potionDuration": 1000
                },
                {
                    "effect": "jump_boost",
                    "potionDuration": 1000
                }
            ],
            "name": "Fire Jumping Banana",
            "glows": true
        }
    ],
    "swords": [
        {
            "name": "God Sword",
            "textureName": "godsword",
            "maxUses": 10,
            "harvestLevel": 0,
            "efficiencyOnProperMaterial": 10,
            "enchantability": 0,            
            "damageVsEntity": 10000
        }
    ],
    "helmets": [
        {
            "name": "Helmet 1",
            "textureName": "helmet1",
            "armorTexture": "armor1",
            "durability": 1,
            "reduction": 1,
            "enchantability": 30,
            "glows":true
        }
    ]
}
```