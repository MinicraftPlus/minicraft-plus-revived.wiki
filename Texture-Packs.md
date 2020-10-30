# Overview

## The Files

### General
The sprites are divided into four files, `items.png`, `tiles.png`, `entities.png`, and `gui.png`. `items.png` stores the item sprites, `tiles.png` the tile sprites, `entities.png` the entity sprites, and `gui.png` stores the font, the Minicraft+ logo, the HUD (hearts, arrow counter), and a few other miscellaneous sprites (e.g. the slash in front of the player).

### Location
The files must be placed in `playminicraft/mods/Minicraft_Plus/resources/`

A zip containing the default textures can be found [here](https://drive.google.com/file/d/1C486MLUIaT2u3apFRUha8mDrKN2Uuo0w/view?usp=sharing)

## Important Quirks

### White
Pure white (RGB 255, 255, 255) can be replaced with any color by the code, specifically this happens with:
* Potions
* Grass and Sand tiles
* Water and lava tiles
* Rock, Hard Rock and Hole tiles
* Stair tiles
* Ore tiles
* The Player sprite
* and the Font

### Image sizes
All 4 files must be the same size as the originals, 256x256 pixels.