###The Structure of a Ludix Game

Before we create a Sprite (`L.objects.Sprite`), we need to take a look at two other objects imperative to the workings of Ludix.js: Scenes (`L.objects.Scene`) and Layers (`L.objects.Layer`).

Scenes are the most basic building block in Ludix.  If you want anything to appear in your game, it needs to be on a Layer in a Scene. Scenes can be anything: a single picture, a title menu, a single level, a parser for all levels, etc.  The Ludix load screen is also a Scene.  Your game can have an unlimited number of Scenes, and only one Scene will be active at any given moment.

Each Scene is made up of Layers, much like common image editing software supports multiple layers in a document.  Scenes can contain an infinite number of Layers, though too many active Layers may significantly slow down your game.  All game objects that are visible, clickable, or updatable should be added to a Layer.  Newly created Scenes contain one layer called `background`, and when Layers are added to a Scene, they appear above existing Layers.  One Layer can exist in multiple Scenes, and the order of the Layers can be changed at any time.  Layers can even contain more Layers; however, nested Layers can not have their own scroll rate or zoom rate.

Enough reading. Let's go make.

###Loading Your Image

To Create a Sprite (`L.objects.Sprite`), we'll need to load an image into the game.  You can use any image you want, but I think it would be super cute if you used this ghost.

![The Ghost from Project Troubadour](https://raw.githubusercontent.com/wiki/Loycifer/Ludix.js/images/ghost.png)

Place the image in the 'resources/textures' path of your game folder.  All the images you intend to use in your game should be either in this folder, or in a subfolder of this folder.

Once you've put the image in the 'textures' folder, we can start editing your main JavaScript file.  The loading of images and other resources happens inside the `L.game.resources` function, so find the section of the JavaScript file that looks like this:

```javascript
L.game.resources = function() {

    //Stuff goes here

};
```

The texture loading function has the following syntax:

```javascript
L.load.texture(string: fileName, string: textureName);
```

The first argument, `fileName`, is the name of the image file.  If you're using the lil' ghost, this argument would be `"ghost.png"`.

The second argument, `textureName`, is the name by which you want to reference your image from within your code.  You can call it anything you want.  Be creative! Be imaginative! How about we call it `"ghost"`?

Place this load function inside the `resources` function.  You should wind up with something like this:

```javascript
L.game.resources = function() {

    L.load.texture("ghost.png","ghost");

};
```

###Making the Ghost Appear

Now we can finally get to making that darn Sprite, am I right?  We're not loading any more images, so it's time to go to the `main` function.  Find the section that looks like this:

```javascript
L.game.main = function() {

    //Stuff goes here

};
```

First we'll need to make a Scene.