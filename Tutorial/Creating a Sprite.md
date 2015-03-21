###The Structure of a Ludix Game

Before we create a Sprite (`L.objects.Sprite`), we need to take a look at two other objects imperative to the workings of Ludix.js: Scenes (`L.objects.Scene`) and Layers (`L.objects.Layer`).

Scenes are the most basic building block in Ludix.  If you want anything to appear in your game, it needs to be on a Layer in a Scene. Scenes can be anything: a single picture, a title menu, a single level, a parser for all levels, etc.  The Ludix load screen is also a Scene.  Your game can have an unlimited number of Scenes, and only one Scene will be active at any given moment.

Each Scene is made up Layers, much like common image editing software supports multiple layers in a document.  Scenes can contain an infinite number of Layers, though too many active Layers may significantly slow down your game.  All game objects that are visible, clickable, or updatable should be added to a Layer.  Newly created Scenes contain one layer called `background`, and when Layers are added to a Scene, they appear above existing Layers.  One Layer can exist in multiple Scenes, and the order of the Layers can be changed at any time.

Enough reading. Let's go make.

###Loading Your Image

To Create a Sprite (`L.objects.Sprite`), we'll need to load an image into the game.  You can use any image you want, but I think it would be super cute if you used this ghost.

![The Ghost from Project Troubadour](https://raw.githubusercontent.com/wiki/Loycifer/Ludix.js/images/ghostLoy.png)

