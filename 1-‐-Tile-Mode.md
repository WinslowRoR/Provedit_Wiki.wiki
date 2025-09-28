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
```json
    "brushes" : [
        {
            "name" : "Base",
            "middle" : [[1, 2]],
            "left" : [[0, 2]],
            "right" : [[2, 2]],
            "top" : [[1, 1], [3, 4], [8, 7], [9, 7]],
            "bottom" : [[1, 3]],
            "topLeft" : [[0, 1], [2, 4]],
            "topRight" : [[2, 1], [4, 4]],
            "bottomLeft" : [[0, 3]],
            "bottomRight" : [[2, 3]],
            "cornerTopLeft" : [[5, 3]],
            "cornerTopRight" : [[3, 3]],
            "cornerBottomLeft" : [[5, 1]],
            "cornerBottomRight" : [[3, 1]]
        }
    ]
}
```