# Pencil Tool

### Selection Area 
* This is where you will select your tiles while in the Tile Mode
# ![img](https://i.imgur.com/HfPrs3r.png)

## Controls
* Selection Area
* * Middle Mouse Button - Drag tileset in selection area
* * Left Mouse Button - Select tile in tileset
* * Hold Left Mouse Button - Drag to select more than one tile
* * Ctrl + Left Mouse Button - Advanced tile selection
* Workspace
* * Left Mouse Button - Place/Draw a Tile
* * Right Mouse Button - Delete/Erase a Tile
## Randomize
* Takes all the tiles you have selected and will randomly pick which tile to draw from your selection
## Size
* Change how many tiles will be drawn when placing down tiles (useful for filling in terrain!)
## Misc
* Clicking on the top left corner of the Selection Area and dragging it around will allow you to resize the window

# Brush Tool
* DISCLAIMER: NONE OF THE VANILLA TILESETS UTILIZE THIS FEATURE, IF YOU WANT TO USE THIS YOU HAVE TO MAKE YOUR OWN BRUSH INSIDE THE .JSON FILE OF A TILESET

* Automatically draws and connects tiles together
# ![img](https://i.imgur.com/47Bxh87.png)

## Size
* Change how many tiles will be drawn when placing down tiles
## Brush
* Change what brush you are using, useful when you got multiple terrain types

## How to setup a brush?
* Brushes in Provedit are setup inside the .json file of a tileset, to make one make a "brushes" field inside your .json and inside it put the fields
shown here
```json
    "brushes" : [
        {
            "name" : "Base",
            "middle" : [[x, y]],
            "left" : [[x, y]],
            "right" : [[x, y]],
            "top" : [[x, y]],
            "bottom" : [[x, y]],
            "topLeft" : [[x, y]],
            "topRight" : [[x, y]],
            "bottomLeft" : [[x, y]],
            "bottomRight" : [[x, y]],
            "cornerTopLeft" : [[x, y]],
            "cornerTopRight" : [[x, y]],
            "cornerBottomLeft" : [[x, y]],
            "cornerBottomRight" : [[x, y]]
        }
    ]
```
* Brushes work with coordinates starting from 0, 0 which starts on the top left corner of your tileset
# ![coordinates example](https://i.imgur.com/I60Fx6t.png)
* To add more variants of a tile to your brush simply add it to the table like so:
```json
"top" : [[x, y], [x, y], [x, y], [x, y], [x, y]]
```