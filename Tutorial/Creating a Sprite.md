### The Structure of a Ludix Game

Before we create a Sprite (`L.objects.Sprite`), we need to take a look at two other objects imperative to the workings of Ludix.js: Scenes (`L.objects.Scene`) and Layers (`L.objects.Layer`).

Scenes are the most basic building block in Ludix.  If you want anything to appear in your game, it needs to be in a Scene. Scenes can be anything: a single picture, a title menu, a single level, a parser for all levels, etc.  The Ludix load screen is also a Scene.  Your game can have an unlimited number of Scenes