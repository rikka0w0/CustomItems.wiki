# Installation
1. [Install Minecraft Forge](http://files.minecraftforge.net/), make sure the versions match.
1. [Download the jar file](https://github.com/rikka0w0/CustomItems/releases) and place it inside `.minecraft/mods`.

# Add the demo block and items
1. Install the mod and launch the game, quit the game after the loading is done. (for config file and folder creation)
1. [Download] (https://github.com/rikka0w0/CustomItems/archive/master.zip)
1. Unzip the file and merge `resourcepacks` from the zip with the one already in `.minecraft`
1. Copy everything from `defaultConfigs` to `.minecraft/config/customitems/`
1. Open `.minecraft/config/customitems-common.toml` with a text editor, change generateData to 3. This will notice the Mod to generate necessary resource packs and data packs.
1. Launch the game. In the log, you may see a lot of warning message saying that blockstate definition cannot be found, dont worry, it is normal. Blockstate definitions and models are loaded every early during the initialization, before we are able to run the resource/data pack generators.
1. Go to settings, and enable the resource packs "customitems_resources" and "customitems_generated". After confirmation, the game will reload all textures.
1. Create a new world and custom blocks and items are there.

# Run the resource/data generators
The resource/data generators generate the client-only resource packs (inclduing blockstate definition files, block/item models and localization Json) and data packs (including block loot tables (which Controls the block drops since 1.13) and item/block tags). The generators can be invoked in two different ways:
1. Change `generateData` in `customitems-common.toml` and launch the game. 1 for client-only resource packs, 2 for data packs and 3 for both. After a successful data generation, `generateData` will be set back to 0.
1. Run command `/customitems generate both` inside a game. After the generation, you need to rejoin the world to reload data packs and press `F3+T` to reload resource packs (e.g. textures). 

__Note:__ \
While the game is running, you cannot add or remove block/items, you can only change a very limit set of properties.

# Folders
If this is your first installation, lanuch the game and wait until the loading is done, these folders will be created for you:
## `.minecraft/config/customitems/`
This is the folder where you should place your CustomItem Json Definition files. These Json files will be read during the initialization of Minecraft. These files defines what new block/item are added into the game.
## `.minecraft/resourcepacks/customitems_resources/assets/customitems`
The root resources folder, contains block/item textures used in the CustomItem Json Definition files, as well as other resources to be loaded into the game (e.g. user-supplied blockstates, block/item models and localization files) \