###Preparing Your Game Folder


If you haven't already, clone or [download](https://github.com/Loycifer/Ludix.js/archive/master.zip) the Ludix.js repository.  In the repository, you'll find a folder called 'build'.  This is the folder you'll want to use to build your game or application.  You can work directly in this folder, move it, copy it, and/or rename it.  You probably should rename it.  Unless your game is called 'build'.

In this folder, you'll see two important files, 'index.html' and 'YOURGAME.js'.  The first is the .html page on which your game runs, and the second is the .js file where you'll be writing your game script.  Go ahead and rename 'YOURGAME.js', and be sure to update 'index.html' accordingly.  For example, if you called your JavaScript file ZombieBaseball.js, find this line in your .html file:

```html
<script src="YOURGAME.js"></script>
```

and replace it with this:

```html
<script src="ZombieBaseball.js"></script>
```

If you decide to use more than one .js file for your game, be sure to load them into the .html file by adding the appropriate &lt;script&gt; tags.  You may also wish to change the &lt;title&gt; tag of the .html file.

The 'Ludix' folder holds the engine source code.  There are two versions, 'Ludix.js', and 'Ludix.min.js'.  The first is the original source with logical variable names and comments, and the second is a much smaller minified version.  For easier debugging, you can instruct your .html file to load 'Ludix.js' instead of 'Ludix.min.js'.  When you're ready to publish your game, you should revert to 'Ludix.min.js' and optionally delete 'Ludix.js'.

The 'resources' folder is where you'll want to place your game assets; images in the 'textures' subfolder, and sound effects and music in the 'sounds' subfolder.