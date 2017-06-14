- [Preparing Your Game Folder](#preparing-your-game-folder)
- [Understanding the Game Template](#understanding-the-game-template)
- [Review](#review)


### Preparing Your Game Folder


If you haven't already, clone or [download](https://github.com/Loycifer/Ludix.js/archive/master.zip) the Ludix.js repository.  In the repository, you'll find a folder called 'build'.  This is the folder you'll want to use to build your game or application.  You can work directly in this folder, move it, copy it, and/or rename it.  You probably should rename it.  Unless your game is called 'build'.

In this folder, you'll see two important files, 'index.html' and 'YOURGAME.js'.  The first is the .html page on which your game runs, and the second is the JavaScript file where you'll be writing your game script.  Go ahead and rename 'YOURGAME.js', and be sure to update 'index.html' accordingly.  For example, if you called your JavaScript file ZombieBaseball.js, find this line in your .html file:

```html
<script src="YOURGAME.js"></script>
```

and replace it with this:

```html
<script src="ZombieBaseball.js"></script>
```

If you decide to use more than one .js file for your game, be sure to load them into the .html file by adding the appropriate &lt;script&gt; tags.  You may also wish to change the &lt;title&gt; tag of the .html file.

The 'Ludix' folder holds the engine source code.  There are two versions, 'Ludix.js', and 'Ludix.min.js'.  The first is the original source with logical variable names and comments, and the second is a much smaller minified version.  For easier debugging, the .html file is set up to use 'Ludix.js'.  When you're ready to publish your game, you should change to 'Ludix.min.js' and optionally delete 'Ludix.js'.

The 'resources' folder is where you'll want to place your game assets; images in the 'textures' subfolder, and sound effects and music in the 'sounds' subfolder.

To make sure that you've done everything correctly, try running the 'index.html' file.  You should see the Ludix loadscreen play; if you see nothing, you may have misconfigured your .html file.

### Understanding the Game Template

Now let's take alook at your main JavaScript file, the one previosuly named 'YOURGAME.js'.  You'll see that this file contains three functions: `L.game.settings`, `L.game.resources`, and `L.game.main`.

`L.game.settings` is where you can specify the initial setup variables for your game.  This function is called once at the start of your game.

`L.game.resources` is where you can load images, sound, and *.ini files into your game.  This function is called once during the first load screen.  Resources loaded in this function contribute to the load screen's progress check.  This ensures that all your resources have been properly loaded before your code attempts to build objects with them.

`L.game.main` is the main entry point of your game.  Object creation and game logic should all start within this function.  Of course, once your game gets larger, you'll probably want to separate your code into multiple pages.  This is entirely possible, as long as your logic begins in the `L.game.main` function.

If all of this made sense to you, then you're ready to move on to the next tutorial: [Creating a Sprite](Creating a Sprite).


### Review

- Download the Ludix.js repository.
- Everything you need is in the `build` folder, feel free to rename it
- Rename `YOURGAME.js`, and update the reference in `index.html`
- Resources belong in sub-folders of the `resources` folder
- Specify settings in function `L.game.settings`
- Load resources in function `L.game.resources`
- Start game logic in function `L.game.main`

Previous | Next
---|---:
[Tutorial](Tutorial)|[Creating a Sprite](Creating-a-Sprite)