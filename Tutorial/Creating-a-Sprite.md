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

###Sir, You're Making a Scene

Now we can finally get to building that darn Sprite... almost.  We're not loading any more images, so it's time to go to the `main` function.  Find the section that looks like this:

```javascript
L.game.main = function() {

    //Stuff goes here

};
```

First we'll need to make a Scene.  Creating a scene instance has the following syntax:

```javascript
new L.objects.Scene(string: sceneName);
```

Let's create a scene called "ghostScene" in the `main` function, and store it in a variable called `ghostScene`.

```javascript
L.game.main = function() {

    var ghostScene = L.objects.Scene("ghostScene");

};
```

As mentioned before, every scene comes with one layer called "background", in our case accessible via `ghostScene.layers.background`.  But our ghost is not a wallflower, he is in fact the ~~life~~ death of the party.  Thus, we should make a layer specifically for the ghosts, and call it "ghostLayer".  We do this using the scene's `.newLayer(string: layerName)` method.  This method will return the created layer, so you can store it in a variable.  On the line after your `ghostScene` declaration, write:

```javascript
    var ghostLayer = ghostScene.newLayer("ghostLayer");
```

Now we can create the Sprite object and add it to the scene's layer. Note that sprites can also be built before scenes, as they exist independently of each other.  The syntax for creating a sprite is as follows:

```javascript
new L.objects.Sprite(string: textureName);
```

The `textureName` argument requires the name you gave the texture upon loading.  Assuming you called the texture "ghost", enter the following line after your `ghostLayer` declaration.

```javascript
    var tomTheGhost = new L.objects.Sprite("ghost");
```

The ghost now exists, but not in a dimension we can see.  We still need to add it to one of the scene's layers.  Since the "ghostLayer" layer is the ghost's lair, your next line in the `main` function should be:

```javascript
    ghostLayer.addObject(tomTheGhost);
```

Remember, if you haven't stored the layer in a variable, you can still access it with `ghostScene.layers.ghostLayer`.

Now that everything is in place, we can tell the engine to set `ghostScene` as the active scene.  This is done using a scene's `.setScene()` method, so add the following line to the end of your `main` function:

```javascript
ghostScene.setScene();
```

Your `main` function should now look like this:

```javascript
L.game.main = function() {

    var ghostScene = new L.objects.Scene("ghostScene");
    var ghostLayer = ghostScene.newLayer("ghostLayer");

    var tomTheGhost = new L.objects.Sprite("ghost");

    ghostLayer.addObject(tomTheGhost);

    ghostScene.setScene();

};
```

With your scene built and set, try running the 'index.html' file.  If all went well, you should see the little ghost sitting at the top left of your screen, silently judging you.

![Succesful Sprite Screenshot](https://raw.githubusercontent.com/wiki/Loycifer/Ludix.js/images/creating-a-sprite.png)