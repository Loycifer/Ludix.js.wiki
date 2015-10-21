- [The Structure of a Ludix Game](#the-structure-of-a-ludix-game)
- [Loading Your Image](#loading-your-image)
- [Sir, You're Making a Scene](#sir-youre-making-a-scene)
- [Upside down. Boy, you turn me.](#upside-down-boy-you-turn-me)
- [Review](#review)

###The Structure of a Ludix Game

Before we create a Sprite (`L.objects.Sprite`), we need to take a look at two other objects imperative to the workings of Ludix.js: Scenes (`L.objects.Scene`) and Layers (`L.objects.Layer`).

![The makeup of a Scene](https://raw.githubusercontent.com/wiki/Loycifer/Ludix.js/images/tutorial-scene.png)

Scenes are the most basic building block in Ludix.  If you want anything to appear in your game, it needs to be on a Layer in a Scene. Scenes can be anything: a single picture, a title menu, a single level, a parser for all levels, etc.  The Ludix load screen is also a Scene.  Your game can have an unlimited number of Scenes, and only one Scene will be active at any given moment.

Each Scene is made up of Layers, much like how common image editing software supports multiple layers in a document.  Scenes can contain an infinite number of Layers, though too many active Layers may significantly slow down your game.  All game objects that are visible, clickable, or updatable should be added to a Layer.  Newly created Scenes contain one layer called `background`, and when Layers are added to a Scene, they appear above existing Layers.  One Layer can exist in multiple Scenes, and the order of the Layers can be changed at any time.  Layers can even contain more Layers; however, nested Layers can not have their own scroll rate or zoom rate.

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

With your scene built and set, save your changes and try running the 'index.html' file. (The load screen can be skipped by pressing 'esc' at any time after the resources have loaded.) If all went well, you should see the little ghost sitting at the top left of your screen, silently judging you.

![Succesful Sprite Screenshot](https://raw.githubusercontent.com/wiki/Loycifer/Ludix.js/images/creating-a-sprite.png)

###Upside down. Boy, you turn me.

The ghost says he'll haunt us if we don't move him to the center of the screen.  We can do this by altering the ghost's `.x` and `.y` properties.  If you've left the game's resolution at 900x600, the center coordinates are 450 and 300.  Insert the following lines at any point after the creation of the Sprite:

```javascript
tomTheGhost.x = 450;
tomTheGhost.y = 300;
```

Alternatively, you can get the game's internal resolution using 'L.system.width' and 'L.system.height', in which case your code would look like this:

```javascript
tomTheGhost.x = L.system.width/2;
tomTheGhost.y = L.system.height/2;
```

Save and run the 'index.html' file, and you'll notice that the ghost appears to be in the bottom right quadrant of the screen, even though we clearly gave him the correct coordinates.  This is because the ghost is being "held" by his `(0,0)` coordinate.  Commonly, you will want to hold a sprite near its center or at its feet.  This can be done by setting the Sprite's `.handle.x` and `.handle.y` properties.  The middle of the ghost's body is around `(93,99)`.  Insert these lines after the previous:

```javascript
tomTheGhost.handle.x = 93;
tomTheGhost.handle.y = 99;
```

Run 'index.html' again, and you should see the ghost sitting smack-dab in the middle of everything.

A Sprite's `.angle` property specifies by how many radians the Sprite should be rotated around its handle.  With the ghost's handle set at the middle of his body, we can rotate him around his axis.  Let's turn the ghost upside down, and hope his sheet doesn't fall off.  Set the ghost's angle to Pi (180 degrees) like so:

```javascript
tomTheGhost.angle = Math.PI;
```

Run 'index.html', and you should see an upside down ghost.

Now the ghost is complaining that he's too small, so let's increase his stage presence.  A Sprite's scale can be set directly using the `.scale.x` and `.scale.y` properties, or by calling the `.setScale(scale)` method.  Try typing:

```javascript
tomTheGhost.scale.x = 2;
tomTheGhost.scale.y = 2;
```

or

```javascript
tomTheGhost.setScale(2);
```

Run 'index.html' to make sure your ghost has doubled in size.

The ghost believes he'd be more frightening if he was a little bit transparent.  Lucky for him, we can accomplish just that by setting his `.alpha` property to a number between 0 (fully transparent) and 1 (fully opaque).  Let's make the ghost halfway transparent by typing the following:

```javascript
tomTheGhost.alpha = 0.5;
```

Run 'index.html', and your ghost should be fading into the purple.  You should end up with something looking like this:

![Succesful Sprite Screenshot](https://raw.githubusercontent.com/wiki/Loycifer/Ludix.js/images/creating-a-sprite-1.png)

If your ghost isn't upside down, transparent, large, and in charge, check to see if your `main` function looks similar to this:

```javascript

L.game.main = function() {

    var ghostScene = new L.objects.Scene("ghostScene");
    var ghostLayer = ghostScene.newLayer("ghostLayer");

    var tomTheGhost = new L.objects.Sprite("ghost");
	tomTheGhost.x = L.system.width/2;
	tomTheGhost.y = L.system.height/2;
	tomTheGhost.handle.x = 93;
	tomTheGhost.handle.y = 99;
	tomTheGhost.angle = Math.PI;
	tomTheGhost.setScale(2);
	tomTheGhost.alpha = 0.5;

    ghostLayer.addObject(tomTheGhost);

    ghostScene.setScene();

};
```

Play around with the ghost's properties, or if you're feeling particularly dangerous, try to create another Sprite to keep this ghost company.  When you're ready to put a little life in our dead friend, continue on to the next tutorial: [The .update(dt) Method](The-.update(dt)-Method).

###Review

- Load an image with `L.load.texture(string: fileName, string: textureName)`
- Create a new Scene with `new L.objects.Scene(string: sceneName)`
- Add a new Layer to a scene with `someScene.newLayer(string: layerName)`
- Create a new Sprite with `new L.objects.Sprite(string: textureName)`
- Add an object to a Layer with `someLayer.addObject(someObject)`
- Set a scene to active with `someScene.setScene()`
- Set a Sprite's position with its `.x` and `.y` properties
- Set a Sprite's handle position with its `.handle.x` and `.handle.y` properties
- Set a Sprite's angle (in radians) with its `.angle` property
- Set a Sprite's scale with `.scale.x` and `.scale.y` or by using `.setScale(number: scale)`
- Set a Sprite's opacity with its `.alpha` property

Previous | Next
---|---:
[Creating a Sprite](Creating a Sprite)|[The .update(dt) Method](The-.update(dt)-Method)