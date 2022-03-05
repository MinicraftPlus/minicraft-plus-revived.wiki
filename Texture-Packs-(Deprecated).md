> Texture Packs are deprecated, this tutorial is for versions prior to 2.1.0-dev2.
# Overview

## The Files
### General
The sprites are divided into four files, `items.png`, `tiles.png`, `entities.png`, and `gui.png`.
`items.png` stores the item sprites, `tiles.png` the tile sprites , `entities.png` the entity sprites, and `gui.png` stores the font, the Minicraft+ logo, the HUD (hearts, arrow counter), and a few other miscellaneous sprites (e.g. the slash in front of the player).
### Location

The spritesheets of the game can be found inside the .jar file, in `resources/textures`, (you must open it with 7zip or Winrar to obtain them).
A zip containing the default textures can be found [here](https://drive.google.com/file/d/1C486MLUIaT2u3apFRUha8mDrKN2Uuo0w/view?usp=sharing), or you can download this repository and go to `src/main/resources/resources/textures`.

### How to use a Texture pack

There are 2 ways to put texture packs in the game:

The recommended way is to compress the spritesheets of the texture pack into a .zip file (no folders inside), then this file should be put in the following folder `playminicraft/mods/Minicraft_Plus/TexturePacks/`, once put, in the game you should check the Texture packs menu in `Options > Texture packs`, there the texture pack will appear, you can put as many Textures packs you want without limit.

The second way requires opening the game's .jar with WinRar or 7Zip. Go to `resources/textures` and replace the spritesheets with the one from the texture pack. This is similar to modding, and is not recommended for the regular player.

Note: Before version 2.0.7-dev5, The Texture packs could be put in "playminicraft mods/Minicraft_Plus/resources/" (you had to create the "resources" folder and add the uncompressed spritesheets inside) then you went to the game, to the Textures option and you changed it to custom. This has been changed into the better method we use now.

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
### Sprite sizes
In `items.png` they will always be 8x8.
In `Entities.png` they will always be 16x16 and always (except for slime sprites, creepers, or Furnitures) they will have 4 animation frames.

It is necessary to know this when making a texture package so that they do not find any kind of problems.