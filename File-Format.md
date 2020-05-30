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
Where "type?" can be ["creativeTabs"](Custom-ItemGroup)(ItemGroups, used to be called Creative Tabs), ["blocks"](Custom-Block), ["items"](Custom-Item), ["foods"](Custom-Food), ["foods"](Custom-Food)