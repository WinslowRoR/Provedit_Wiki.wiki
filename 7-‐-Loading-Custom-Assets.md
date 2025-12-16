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
* For loading assets into RoRR using RoRR Modding Toolkit use the [Resources Function](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Resources)
* For loading assets using ReturnsAPI use the [Sprites Function](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Sprite) 
* For further information on how to put your stage into RoRR please look at the [RoRR Modding Toolkit Stage page](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage) or [ReturnsAPI Stage page](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage) (Depends on which you're using to code your mod!)