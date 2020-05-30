Parent tag: "items"

# Required fields
`name`: \
The name of the Block, can be any characters. If This `registryName` is not set, this field should only contains letters (a to z, Both lower and upper cases), numbers, `. `and `_`.

# Registration name (Highly recommended)
`registryName`:\
This is the name which can be referenced by other in-game objects. Although being optional, this field should be set where possible. When left unset, CustomItems will generate one from the field `name`, in this case, spaces will be converted into `_`. If a valid registryName cannot be generated, an exception will be thrown.

# Textures (Optional)
`textureName`: \
Set the inventory texture of the item. Format should be "<namespace>:<path>/<textureFileName>". If <namespace> is omitted, the default namespace `customitems` will be used, in this case, the game looks for textures in `.minecraft/resourcepacks/customitems_resources` and `.minecraft/resourcepacks/customitems_generated`. <path> is unnecessary in most case, unless you want to specify the full path of a texture file. The <textureFileName> should not contain file name extensions like `.png`. Examples:
1. A texture in `.minecraft/resourcepacks/customitems_resources/assets/customitems/textures/item`: `"textureName":"banana"`
1. A vanilla texture: `"textureName":"minecraft:diamond"`

Note:
1. __If `textureName` is unset, the game will use the `registryName` to locate the texture, this is called the default texture.__
2. __Texture names should only contains lower case letters, `/`, `_` and `.`__

# Other Optional fields
1. `creativeTab`: \
What item group (used to be called a creative tab) the block will show up in. If omitted, the item will be added to the default tab of the mod.
1. `registerOrder`: \
Controls the order of the item shown in the item group. If omitted, the order is random.
1. `glows`: \
Set to "true" gives the item an enchanted sparkle, similiar to that of a Golden Apple. Default value is "false".

# Example:
```
{
...
    "items": [
        {
            "name": "Coin",
            "registryName": "coin",
            "textureName": "coin2",
            "maxStackSize": 16,
        }
    ],
...
}
```