- [Is Delta-Time Like Hammer-Time?](#is-delta-time-like-hammer-time)
- [Walk This Way](#walk-this-way)
- [Don't Let Him Escape](#dont-let-him-escape)
- [We All Float Down Here](#we-all-float-down-here)
- [Review](#review)

###Is Delta-Time Like Hammer-Time?

No, why would you think that?  In mathematics, Delta represents change, so Delta-Time means "change in time".  In the context of a game loop, Delta-Time or `dt` is the amount of time that has passed between the current frame and the previous frame.  This number is useful in systems like JavaScript, where the frame rate is variable instead of fixed.

In Ludix.js, `dt` is given in number of seconds.  Hence, if you want a Sprite to move right at 20 pixels per second, you need to increase its `.x` property by `20 * dt` in the Sprite's `.update(dt)` method.



###Walk This Way

We'll be using the code generated in the previous tutorial.  Start by restoring the ghost's angle, scale, and alpha properties, and setting its .x property to `100`.  You should wind up with a `main` function like this:

```javascript
L.game.main = function() {

    var ghostScene = new L.objects.Scene("ghostScene");
    var ghostLayer = ghostScene.newLayer("ghostLayer");

    var tomTheGhost = new L.objects.Sprite("ghost");
	tomTheGhost.x = 100;
	tomTheGhost.y = L.system.height/2;
	tomTheGhost.handle.x = 93;
	tomTheGhost.handle.y = 99;

    ghostLayer.addObject(tomTheGhost);

    ghostScene.setScene();

};
```

Your ghost should be back to his original size, right side up, standing at the left side of your screen.  Let's give him an update method that makes him walk to the other side of the screen.

Add the following method to the ghost, preferably before the ghost is added to the layer:

```javascript
tomTheGhost.update = function(dt) {

};
```

Make sure to include `dt` as the function's first argument, or you will not be able to access the frame's Delta-Time.

In the update function, you use the keyword `this` to refer to the parent object.  Hence, to access the ghost's `.x` coordinate, you can type `this.x`.  To increase the ghost's `.x` coordinate by 20 pixels per second, type the following line inside the `.update` function:

```javascript
    this.x += 20 * dt;
```

Save and try it out!  It's alive... IT'S ALIVE! Also, it's very slow.  Let's up his speed to 200 pixels per second:

```javascript
tomTheGhost.update = function(dt) {
    this.x += 200 * dt;
};
```

Look at him go! He's not coming back.  Let's give the ghost a `.speed` property for more flexibility, by typing the following after the ghost's creation:

```javascript
tomTheGhost.speed = 200;
```

Then, inside the ghost's `.update` method, change the `200` to `this.speed`.  Your `main` function should look like this:

```javascript
L.game.main = function() {

    var ghostScene = new L.objects.Scene("ghostScene");
    var ghostLayer = ghostScene.newLayer("ghostLayer");

    var tomTheGhost = new L.objects.Sprite("ghost");
	tomTheGhost.x = 100;
	tomTheGhost.y = L.system.height/2;
	tomTheGhost.handle.x = 93;
	tomTheGhost.handle.y = 99;
	tomTheGhost.speed = 200;

	tomTheGhost.update = function(dt) {
		this.x += this.speed * dt;
	};

    ghostLayer.addObject(tomTheGhost);

    ghostScene.setScene();

};
```

###Don't Let Him Escape

Let's tell the ghost to turn around when he hits the edge of the screen.  To do this, we need to add an `if` statement to the ghost's update function.  First, we'll want to check if the ghost's `.x` coordinate is greater than the width of the screen, and if the ghost's speed is a positive value. If both of these condition are true, we tell the ghost to multiple his speed by `-1` in order to reverse it.  Add the following line to the ghost's update function:

```javascript
if (this.x > L.system.width && this.speed > 0)
{
	this.speed *= -1;
}
```

Now you should see the ghost change direction when he hits the right side of the screen, but now he disappears off the left side.  Let's update the `if` statement to check for this too:

```javascript
if ((this.x > L.system.width && this.speed > 0)
    || (this.x < 0 && this.speed < 0))
{
	this.speed *= -1;
}
```


Now he's bouncing from left to right, right?  Let's shrink his boundaries to keep him from slipping off the edges like that.  We'll make them 100 pixels tighter on each side, so update your if statement conditions like so:

```javascript
if ((this.x > L.system.width-100 && this.speed > 0)
    || (this.x < 100 && this.speed < 0))
{
	this.speed *= -1;
}
```

Let's also make him stop moonwalking.  You can flip a Sprite around by using its `.flipHorizontal()` and `.flipVertical()`methods.  Make the ghost turn around by using the `.flipHorizontal()` method.  Add it into the `if` statement:

```javascript
if ((this.x > L.system.width-100 && this.speed > 0)
    || (this.x < 100 && this.speed < 0))
{
	this.speed *= -1;
	this.flipHorizontal();
}
```

If all went well, your ghost should be properly running back and forth.  Your `main` function should now look something like this:

```javascript
L.game.main = function() {

    var ghostScene = new L.objects.Scene("ghostScene");
    var ghostLayer = ghostScene.newLayer("ghostLayer");

    var tomTheGhost = new L.objects.Sprite("ghost");
	tomTheGhost.x = 100;
	tomTheGhost.y = L.system.height/2;
	tomTheGhost.handle.x = 93;
	tomTheGhost.handle.y = 99;
	tomTheGhost.speed = 200;

	tomTheGhost.update = function(dt) {
		this.x += this.speed * dt;
		if ((this.x > L.system.width-100 && this.speed > 0)
			|| (this.x < 100 && this.speed < 0))
		{
			this.speed *= -1;
			this.flipHorizontal();
		}
	}

    ghostLayer.addObject(tomTheGhost);

    ghostScene.setScene();

};
```

###We All Float Down Here

Walking left and right is pretty fancy, but not exactly what one would call scary.  What our ghost really needs is a sine wave to follow.  To use a sine wave, we'll need to keep track of time passed, so let's give the ghost a new property and set to 0:

```javascript
tomTheGhost.sinTimer = 0;
```

Now we'll need to update the timer on every loop, so add the following line to the end of the update function:

```javascript
this.sinTimer += dt;
```

The Sprite's `.offset.x` and `offset.y` properties would be the best place to implement the sine wave.  This allows us to offset the Sprite's y position without changing the `.y` property.  The formula we want to use is `sin(time * Pi * 2 / cyclesPerSecond) * amplitude`.  So, to have our ghost float 50 pixels up and down every 3 second, add the following line to the end of the update function:

```javascript
this.offset.y = Math.sin(this.sinTimer * Math.PI * 2/3) * 50;
```

Save and run the script.  Your ghost should by busting out a sine wave like nobody's business.  Your `main` function should look like this:

```javascript
L.game.main = function() {

    var ghostScene = new L.objects.Scene("ghostScene");
    var ghostLayer = ghostScene.newLayer("ghostLayer");

    var tomTheGhost = new L.objects.Sprite("ghost");
	tomTheGhost.x = 100;
	tomTheGhost.y = L.system.height/2;
	tomTheGhost.handle.x = 93;
	tomTheGhost.handle.y = 99;
	tomTheGhost.speed = 200;
	tomTheGhost.sinTimer = 0;

	tomTheGhost.update = function(dt) {
		this.x += this.speed * dt;
		if ((this.x > L.system.width-100 && this.speed > 0)
			|| (this.x < 100 && this.speed < 0))
		{
			this.speed *= -1;
			this.flipHorizontal();
		}
		this.sinTimer += dt;
		this.offset.y = Math.sin(this.sinTimer * Math.PI * 2/3) * 50;
	}

    ghostLayer.addObject(tomTheGhost);

    ghostScene.setScene();

};
```

Play around with the numbers if you want, and when you're ready, continue on to MOUSE INPUT (coming soon).

###Review

- Delta-Time (`dt`) is the number of seconds since the previous frame
- An object's `.update` method runs once per frame
- Edit an object's update method with `someObject.update = function(dt) {...}`
- Give an object a `.speed` property, and update its position with `this.x += this.speed*dt`
- Flip a Sprite using its `.flipHorizontal()` and `.flipVertical()` methods
- Keep track of time passed by adding `dt` to a custom timer value
- Use a Sprite's `.offset.x` and `.offset.y` properties to alter its position around an anchor position

Previous | Next
---|---:
[Creating a Sprite](Creating a Sprite)|Mouse Input