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

Same rule applies to sub fields of `multipleTextures`. The `multipleTextures` contains 6 sub fields: ypos, yneg, xpos, xneg, zpos and zneg. They controlls the texture of each side of the block. For a normal block, `multipleTextures` takes priority over `textureName`. For other block types, please refer to their sections.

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


1. `harvestLevel`: \
The level of the pickaxe needed to mine the block. This doesn’t apply to shovel blocks or axe blocks. Default value is 0.
1. `toolClass`: \
The tool to mine this block, can be: "axe", "pickel" or "shovel".