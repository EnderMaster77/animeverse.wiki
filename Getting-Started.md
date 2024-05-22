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
Animeverse splits their files into 4 main folders: Assets, Scenes, Scripts and Sounds. For you, the most important will be Assets and Scenes. The assets folder contains art like animations. Scenes contain scenes, which can vary from being a character, stage, menu or anything else. Inside the Scenes folder, you will find more folders. Open the characters folder and duplicate the folder called template. Rename it to your character's name. Enter the renamed folder and rename template.tscn to your character's name. This folder will contain all nodes related to your character, such as attacks or the sprite node. Inside the assets folder, enter the Characters folder and create a new folder with your characters name. Put all of your character's art in that folder.

**NOTE:** While not strictly necessary, it is highly recommended that you follow this structure to keep everything organized.

## Editing your character
To edit you character's stats, go to your character's folder in the scenes folder and open the renamed .tscn file, then click on the CharacterBody2D node on the left. The inspector on the right should show a myriad of properties that can be tweaked. To see what they do, hover over them.
To change the character's health, click on the HealthComponent node and check the values in the inspector.

### Creating attacks
Before we get to creating the attacks, you need to know how attacks work in Animeverse. Inside of the character scene, there is an attack manager that manages attacks. You can attach hitbox managers to that attackmanager to make an attack. Inside the hitbox manager, you can set indiviual hitboxes with different sizes, damages and properties. You can also chain these hitboxes together to create an attack like a flurry of punches. 

To create an attack, check the attacks folder in your character's folder in scenes. In there, there should be light, h0-h5, alight, ah0-ah5. Attacks that start with an A can only be used while the character is awakened. To edit one of these attacks, double click them in the editor. Inside the attack's scene, you will see Area2D nodes on the left but not on the scene viewer. To be able to see the hitboxes, click on the grey eye on the right of the hitbox. I would recommend only having one visible at a time. To change the size of the hitbox, select the scale tool at the top and drag the arrows. On the right, you will see  all the stats that can be changed in that hitbox. You may notice the Attack transition and auto transition properties near the bottom. Selecting auto transition means that after the cooldown, the next hitbox will enable. If this is off, you will need to attack again for this to happen.