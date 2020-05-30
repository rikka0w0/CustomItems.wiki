Type tag: "creativeTabs"

# Required fields
1. `tabLabel`: \
The name of the ItemGroup, can be any characters. If This `registryName` is not set, this field should only contains letters (a to z, Both lower and upper cases), numbers, `. `and `_`.
1. `iconItem`: \
The item used for the tab icon, e.g. `minecraft:item_frame`.

# Registration name (Highly recommended)
`registryName`:\
This is the name which can be referenced by other in-game objects. Although being optional, this field should be set where possible. When left unset, CustomItems will generate one from the field `name`, in this case, spaces will be converted into `_`. If a valid registryName cannot be generated, an exception will be thrown.

# Example:
```
{
...
    "creativeTabs": [
	    {
	        "tabLabel": "1.8 Stuff",
	        "iconItem": "customitems:sea_lantern"
	    }
    ],
...
}
```