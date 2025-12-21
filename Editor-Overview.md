> [!IMPORTANT]
> Our editor uses `DirectX` and must be ran in Windows, but you can host and play your game on any desktop os that supports `OpenGL`.\
> At this moment, there are no plans to release a version for other platforms.
## Overview
Our editor is very advanced and can be fairly daunting at first. This page will quickly give name to each of the panels/areas and provide an overview for what they're for.

<img width="594" height="353" alt="image" src="https://github.com/user-attachments/assets/d318a1a0-496d-4732-8c9f-68d01e9e4cfe" />

## Map Editor
Let's start with the big area in the middle. This is the map editor. Unlike the image above, your map is probably empty.

Working with the Map Layers panel on the left you can place tiles from tilesets on your map to start designing your game world.

**Start Mapping:**
* Click on the Pen Tool `Pen Tool` <img src="http://www.ascensiongamedev.com/resources/filehost/a20847da4a43f52234ccda97b1125a88.png" width="20"> in the menubar above your map.
* Select Tiles in the Map Layers pane.
* Use your mouse to select a tile or group of tiles to place in your empty map. [<img src="https://www.svgrepo.com/show/295534/view.svg" width="20">](https://s3.us-east-2.amazonaws.com/ascensiongamedev/filehost/03856cde2da1c67f07b0123b90b6b0dc.gif)
* Finally click and drag your mouse on the empty map to place your selected tiles. [<img src="https://www.svgrepo.com/show/295534/view.svg" width="20">](https://s3.us-east-2.amazonaws.com/ascensiongamedev/filehost/03856cde2da1c67f07b0123b90b6b0dc.gif)
* Congratulations, you're mapping! Don't forget to save your changes by hitting the save icon in the top left of your screen. 

## Map Layers

This is the area where you select different tiles, attributes, lights, events, and npcs to place on the map.

### Map Layers
* Tiles are the graphics that actually make up the game world.
* Attributes are placed on top of the tiles and tell the game how the player can interact with them. Attributes include blocks (to prevent players from reaching unwanted areas), warps (to move a player inside houses or to different parts of the world), animations, and more!
* Lights are lights. Eventually you will configure how you want time to pass in your game and if you want your game to get dark at night. If so, you can place lights on the map to provide some really cool effects.
* Events are pretty complex. We will touch up on those later. In short they help you create your game's story, interactions with npcs, provide quests, puzzles, and so much more!
* The NPC tab is last but not least, this is how you add combatable entities/monsters/bosses to your game world. More on that later.

## Map List
> A large game may have dozens or hundreds of maps. The map list is where you can navigate to and organize the maps you have created.

Double clicking a map on this list will open that map for you to edit. You can create folders, re-order maps, rename maps, and delete maps on this list.

<img width="288" height="248" alt="image" src="https://github.com/user-attachments/assets/b95224cb-ea70-458f-ad1a-33538028885c" />

## Map Properties

The map properties pane allows you to customize various settings for your map such as background music, the map name, weather options, whether or not the map is a combat zone, lighting, and more.

## Extra Notes

Open your `File -> Options` menu. Here you can click the `Browse` button and select your `Intersect Client.exe`.

<img width="20" height="19" alt="image" src="https://github.com/user-attachments/assets/f526119f-761c-4c69-9d09-dbd90bad29ed" /> After doing so, you will be able to hit the green play icon in the menu bar to launch your client at any time.