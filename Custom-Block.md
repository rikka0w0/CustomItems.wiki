# Required fields
`name`: \
The name of the Block, can be any characters. If This `registryName` is not set, this field should only contains letters (a to z, Both lower and upper cases), numbers, `. `and `_`.

# Registration name (Highly recommended)
`registryName`:\
This is the name which can be referenced by other in-game objects. Although being optional, this field should be set where possible. When left unset, CustomItems will generate one from the field `name`, in this case, spaces will be converted into `_`. If a valid registryName cannot be generated, an exception will be thrown.

# Textures (Optional)
`textureName`\