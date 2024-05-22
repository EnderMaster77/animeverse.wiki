# Getting Started

To start, you'll need a few things.
 - Godot
 - Very Basic Knowledge of Godot and Game Development

AnimeVerse uses a development version of Godot at the moment for [Wayland](https://en.wikipedia.org/wiki/Wayland_(protocol)) support. This version of Godot can be downloaded [here](https://godotengine.org/download/archive/4.3-dev5/).

If you want to learn the ropes of Godot, I suggest checking out [this](https://www.youtube.com/watch?v=LOhfqjmasi0&t=2374s) video made by Brackeys on godot. It covers basic game development incredibly well and is more than enough for adding characters to this game. I will try to make scripting optional or obsolete  in this game so that it's as easy as possible to develop and make characters. 

## Setting Up the project
### Downloading the code
Before being able to do anything, you should first download the game's code. You can do that by going to the code tab and pressing the big green button that says code. Then, in the menu that opened, click on download ZIP. After it finishes downloading, extract the ZIP folder.
### Importing the project
Once the code has been downloaded, open godot and at the top left, press the import button and navigate to the extracted folder. Then, press import and edit. You should now be able to edit the game.

## Animeverse's file structure
Animeverse splits their files into 4 main folders: Assets, Scenes, Scripts and Sounds. For you, the most important will be Assets and Scenes. The assets folder contains art like animations. Scenes contain scenes, which can vary from being a character, stage, menu or anything else. Inside the Scenes folder, you will find more folders. Open the characters folder and duplicate the folder called template. Rename it to your character's name. This folder will contain all nodes related to your character, such as attacks or the sprite node. Inside the assets folder, enter the Characters folder and create a new folder with your characters name. Put all of your character's art in that folder.

**NOTE:** While not strictly necessary, it is highly recommended that you follow this structure to keep everything organized.