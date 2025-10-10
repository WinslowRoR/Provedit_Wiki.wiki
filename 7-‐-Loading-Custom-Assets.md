## Basic Info
* Here you are required to have atleast a *little* amount of knowledge about coding!!! (Specifically .lua and .json !!!)
* Any text editor is good for the .json and .lua files but I personally recommend [Visual Studio Code](https://code.visualstudio.com) or [Notepad++](https://notepad-plus-plus.org)

## Loading custom assets into Provedit
* All of provedit’s assets are loaded in with .json files. To load an asset into provedit you need to have an .png and a .json file of your asset in provedit’s directory 
* (rorr-provedit/resources/editor/tilesets) 
* (rorr-provedit/resources/editor/backgrounds) 
* (rorr-provedit/resources/editor/tilesets) 
# ![preview_json](https://i.imgur.com/kCf1RYF.png)
*Desolate Forest tileset .json file example*
# ![EXAMPLE_JSON](https://i.imgur.com/wodFoaZ.png)
# ![example_files](https://i.imgur.com/arNt5Sj.png)
## Loading custom tilesets/assets in-game
* When loading your map assets into the game make sure they load in *before* the .rorlvl itself! This is because when a .rorlvl file is loaded in it looks for all the assets, if it can't find them it will error.
* For Tilesets, Backgrounds and other sprites use
```lua
Resources.sprite_load(Namespace, SpriteName, path.combine(path), frames, xorigin, yorigin)
```
* (Note that the xorigin and yorigin should always be 0 for tilesets and backgrounds!!!)