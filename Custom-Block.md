Parent tag: "blocks"

# Required fields
`name`: \
The name of the Block, can be any characters. If This `registryName` is not set, this field should only contains letters (a to z, Both lower and upper cases), numbers, `. `and `_`.

# Registration name (Highly recommended)
`registryName`:\
This is the name which can be referenced by other in-game objects. Although being optional, this field should be set where possible. When left unset, CustomItems will generate one from the field `name`, in this case, spaces will be converted into `_`. If a valid registryName cannot be generated, an exception will be thrown.

# Textures (Optional)
`textureName`: \
Set texture of all sides. Format should be "<namespace>:<path>/<textureFileName>". If <namespace> is omitted, the default namespace `customitems` will be used, in this case, the game looks for textures in `.minecraft/resourcepacks/customitems_resources` and `.minecraft/resourcepacks/customitems_generated`. <path> is unnecessary in most case, unless you want to specify the full path of a texture file. The <textureFileName> should not contain file name extensions like `.png`. Examples: \
1. A texture in `.minecraft/resourcepacks/customitems_resources/assets/customitems/textures/block`: `"textureName":"prismarine_bricks"`
1. A vanilla texture: `"textureName":"minecraft:stone"`

Same rule applies to sub fields of `multipleTextures`. The `multipleTextures` contains 6 sub fields: ypos, yneg, xpos, xneg, zpos and zneg. They controlls the texture of each side of the block. `multipleTextures` takes priority over `textureName`. __If both fields are unset, the game will use the `registryName` to locate the texture, this is called the default texture.__

__Texture names should only contains lower case letters, `/`, `_` and `.`__

# Other Optional fields
1. `renderLayer`: \
On which layer Minecraft should render the block. Valid options are: `solid`(no alpha), `cutout`(fully transparent or opaque), `cutout_mipped`(fully transparent or opaque), `translucent` (true alpha, can handle semi-transpart) and `translucent_no_crumbling`.
1. `creativeTab`: \
What item group (used to be called a creative tab) the block will show up in. If omitted, the item will be added to the default tab of the mod.
1. `registerOrder`: \
Controls the order of the item shown in the item group. If omitted, the order is random.
1. `maxStackSize`: \
Value Range: (Min:1, Max:64) - The max stack size. If omitted, default to 64.
1. `hardness`: \
How hard is to mine this block. Default value is 2.
1. `resistance`: \
How much the block is resistant to explosion. Default value is 10.
1. `slipperiness`: \
Default value is 0.6. Examples: Common Blocks: 0.6, ice: 0.98.
1. `stepSound`: \
The sound that makes when you walk on this block. ([Step sound list](https://github.com/rikka0w0/CustomItems/blob/master/src/main/java/me/otho/customItems/block/SoundTypeLookUp.java)) Default value is "stone".
1. `material`: \
Sets the block to a particular material. ([Material list](https://github.com/rikka0w0/CustomItems/blob/master/src/main/java/me/otho/customItems/block/MaterialLookUp.java)) Default value is "rock".
1. `isOpaque`: \
his sets wheather the block does not allow light pass through it. Default value is true. \
1. `lightOpacity`: \
Value Range: (min: 0, max: 255) - This sets how light travels trough a block. Default value is 2. Example: Water has a value of 3.
1. `lightLevel`: \
Value Range: (min: 0, max: 15) - This sets the light level from a block. The value reflects light levels. Default value is 0.
1. `flammability`: \
Value Range: (min: 0) - Set how quickly a block can potentially catch fire. Default value is 0. \
__Note: These values are relative values, not exact time values. For more information click here. [Minecraft fire info](https://minecraft.gamepedia.com/Fire#Burning_blocks)__
1. `fireEncouragement`: \
Value Range: (min: 0) - Set the block’s ability to sustain adjacent fire. Default value is 0. \
__Note: These values are relative values, not exact time values. For more information click here. [Minecraft fire info](https://minecraft.gamepedia.com/Fire#Burning_blocks)__
1. `isCollidable`: \
Can the block block movements? Default value is true.
1. `harvestLevel`: \
The level of the pickaxe needed to mine the block. This doesn’t apply to shovel blocks or axe blocks. Default value is 0.
1. `toolClass`: \
The tool to mine this block, can be: "axe", "pickel" or "shovel".

# Item Drops (Optional, for block loot table generation)
If the following fields are not set, the block will always drop it self when breaking using the correct tool.
1. `breaks`: \
If the block breaks when harvested without silkTouch, like glass. Default value is false.
1. `canSilkHarvest`: \
If harvested with a silktouch enchanted tool, will it drop the block or not? Set this to true and it will be destroyed glass like blocks. Default value is false.
1. `dropItemName`: \
The name of the item that is dropped when harvesting this block. If there is a item set, the block wont drop an item block of this block. Example: `"dropItemName": "minecraft:diamond"`.

The these three fields are used for block loot table generation, its combination controls the drop behavior of the block drop:
```
                                                          Normal drop    | Silk touch drop  | Example
dropItemName not set, canSilkHarvest=false, breaks=false: original block | original block   | Wood
dropItemName not set, canSilkHarvest=true , breaks=false: original block | original block   | Wood
dropItemName is set , canSilkHarvest=false, breaks=false: dropItemName   | dropItemName     |
dropItemName is set , canSilkHarvest=true , breaks=false: dropItemName   | original block   | Coal ore
dropItemName not set, canSilkHarvest=false, breaks=true : NOTHING        | NOTHING          |
dropItemName not set, canSilkHarvest=true , breaks=true : NOTHING        | original block   | Glass
dropItemName is set , canSilkHarvest=false, breaks=true : NOTHING        | NOTHING          |
dropItemName is set , canSilkHarvest=true , breaks=true : NOTHING        | dropItemName     |
```
if `dropItemName` is set, `canSilkHarvest` is set to true and `breaks` is set to false, the following field will be used to generate bonus items:
1. `minItemDrop`: \
The minimum ammount of items to drop from this block. Default value is 1.
1. `maxItemDrop`: \
The maximum ammount of items to drop from this block. Default value is 1.
1. `eachExtraItemDropChance`
Value Range: (min: 0, max: 100) - The chance to drop extra item when the correct fortune enchanted tool is used. Default value is 0.

# Block types
`type`: \
The type of the block, if omitted, the default value is "normal".
## `normal`
A cube occupied the entire 1x1x1 space. The textures are set by `textureName` or `multipleTextures`, `multipleTextures` takes the priority.
## `falling`
Similar to `normal`, but affected by gravity like sand and gravel.
## `fence`, `gate`, `wall` and `trapdoor`
The textures are set by `textureName`. Or the default texture.
## `slab` and `stairs`
The textures can set by `multipleTextures`: yneg for bottom, ypos for top and zneg for sides. Fallback to `textureName` or the default texture is supported.
## `pane`
The textures can set by `multipleTextures`: ypos for the front and zneg for edges. Fallback to `textureName` or the default texture is supported.
## `door`
The textures can set by `multipleTextures`: ypos for the upper half and yneg for the lower half. Fallback to `textureName` or the default texture is supported, although highly not recommended.

#Example:
```
{
    "blocks":
    [
        {
            "name": "Block 1",
            "registryName": "block_1",
            "textureName": "block1texturename"
        },
        {
            "name": "Block2",
            "material": "rock",
            "hardness": 1,
            "resistance": 2,
            "lightLevel": 0.2,
            "harvestLevel": 0,
            "dropItemName": "minecraft:apple",
            "minItemDrop": 5,
            "maxItemDrop": 10,
            "eachExtraItemDropChance": 75,
            "multipleTextures":{
                "yneg":"side_1",
                "ypos":"side_2",
                "zneg":"side_3",
                "zpos":"side_4",
                "xneg":"side_5",
                "xpos":"side_6"
            }
        },
        ...
        {
            "name": "Block X",
            "creativeTab": "Random Tab",
            "textureName": "BlockXTextureName",
            "material": "Material",
            "toolClass":"ToolClass",
            "hardness": 0,
            "resistance": 0,
            "lightLevel": 0,
            "harvestLevel": 0
        }
    ]
}
```