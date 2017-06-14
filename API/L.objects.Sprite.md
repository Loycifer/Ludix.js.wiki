- [L.objects.Sprite(...)](#lobjectssprite)
  - [Instance Properties](#instance-properties)
    - [.alpha](#alpha)
    - [.angle](#angle)
    - [.center.x](#centerx)
    - [.center.y](#centery)
    - [.handle.x](#handlex)
    - [.handle.y](#handley)
    - [.height](#height)
    - [.isClickable](#isclickable)
    - [.offset.x](#offsetx)
    - [.offset.y](#offsety)
    - [.scale.x](#scalex)
    - [.scale.y](#scaley)
    - [.texture](#texture)
    - [.visible](#visible)
    - [.width](#width)
    - [.x](#x)
    - [.y](#y)
    - [.z](#z)
  - [Instance Methods](#instance-methods)
    - [.autoDraw(...)](#autodraw)
    - [.centerHandle()](#centerhandle)
    - [.draw(...)](#draw)
    - [.drawBoundingBox(...)](#drawboundingbox)
    - [.flipHorizontal(...)](#fliphorizontal)
    - [.flipVertical(...)](#flipvertical)
    - [.getScreenX()](#getscreenx)
    - [.getScreenY()](#getscreeny)
    - [.getVertices()](#getvertices)
    - [.getX()](#getx)
    - [.getY()](#gety)
    - [.handleClick(...)](#handleclick)
    - [.isClickedPrecise(...)](#isclickedprecise)
    - [.multiplyScale(...)](#multiplyscale)
    - [.onClick(...)](#onclick)
    - [.pushPosition(...)](#pushposition)
    - [.setHandle(...)](#sethandle)
    - [.setScale(...)](#setscale)
    - [.update(...)](#update)

---

### L.objects.Sprite(...)
Creates a new Sprite instance.  Sprites are game objects that can be represented with an image, such as characters, scenery, and backgrounds.  Sprite objects are made visible and interactive by adding them to one of a Scene's Layers.

##### Syntax
```javascript
new L.objects.Sprite(string: textureName, object: options);
```

##### Parameters
- **textureName** - *Required.* The name of the Sprite's desired texture.
- **options** - *Optional.* This object can contain properties you wish to have applied to the Sprite during construction.

##### Example
```javascript
var heroPlayer = new L.objects.Sprite('heroTexture',{x:100;y:200});
```

[Back to top](#top)

---

### Instance Properties

### .alpha

Holds the alpha value of the Sprite object.  This controls the Sprite's opacity.  Can accept any value between `0` and `1.0`. The default value of `1.0` makes the Sprite fully opaque, while an alpha value of `0` renders the Sprite fully transparent.

##### Type
float

##### Example
```javascript
var cloud = new L.objects.Sprite('cloudTexture');
cloud.alpha  = 0.8;
```

[Back to top](#top)

---

#### .angle
Holds the Sprite's angle.  The angle value is expressed in Radians.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.angle = Math.PI / 2; //Rotates the hero by 90 degrees
```

[Back to top](#top)

---

#### .center.x
*Read-only.* Returns the x coordinate of the Sprite's center.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
var heroCenterX = hero.center.x;
```

[Back to top](#top)

---

#### .center.y
*Read-only.* Returns the y coordinate of the Sprite's center.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
var heroCenterY = hero.center.y;
```

[Back to top](#top)

---

#### handle.x
Holds the x-coordinate of the Sprite's handle.  This is the location by which the sprite is "held".  The default value is `0`.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.handle.x = hero.center.x; //Centers the x-coordinate of the Sprite's handle
```

[Back to top](#top)

---

#### .handle.y
Holds the y-coordinate of the Sprite's handle.  This is the location by which the sprite is "held".  The default value is `0`.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.handle.y = hero.center.y; //Centers the y-coordinate of the Sprite's handle
```

[Back to top](#top)

---

#### .height
Holds the height in pixels of the Sprite object. The Sprite inherits its height value from the texture during construction.  If this fails, the height value remains `0` and may have to be set manually.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
var heroHeight = hero.height;
```

[Back to top](#top)

---

#### .isClickable
Determines whether the Sprite should respond to mouse clicks.  Default value is `true`.

##### Type
boolean

##### Example
```javascript
var unresponsiveHero = new L.objects.Sprite('heroTexture');
unresponsiveHero.isClickable = false;
```
[Back to top](#top)

---
#### .offset.x
Holds the x-coordinate of the Sprite's offset.  This can be used to adjust the Sprite's x position without overwriting its `.x` property.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.offset.x = 100; //The hero appears 100 pixels to the right of his x position
```

[Back to top](#top)

---
#### .offset.y
Holds the y-coordinate of the Sprite's offset.  This can be used to adjust the Sprite's y position without overwriting its `.y` property.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.offset.y = 100; //The hero appears 100 pixels lower than his y position
```

[Back to top](#top)

---

#### .scale.x
Holds the factor of the Sprite's width.  The default value of `1` keeps the Sprite at its original width.  Lower values compress the Sprite horizontally, while higher values stretch the Sprite horizontally.

##### Type
float

##### Example
```javascript
var fatHero = new L.objects.Sprite('heroTexture');
fatHero.scale.x = 2; //The hero's apparent width is doubled
```

[Back to top](#top)

---

#### .scale.y
Holds the factor of the Sprite's height.  The default value of `1` keeps the Sprite at its original height.  Lower values compress the Sprite vertically, while higher values stretch the Sprite vertically.

##### Type
float

##### Example
```javascript
var tallHero = new L.objects.Sprite('heroTexture');
tallHero.scale.y = 2; //The hero's apparent height is doubled
```

[Back to top](#top)

---

#### .texture
Holds a reference to the Sprite's texture. Can be changed manually.  When manually changing a texture, the Sprite's dimensions may have to be manually updated as well.

##### Type
object | image

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.texture = L.textures['poisonedHeroTexture'];
```

[Back to top](#top)

---
#### .visible
Determines whether the Sprite should be visible or invisible.  The default value is `true`.

##### Type
boolean

##### Example
```javascript
var invisibleHero = new L.objects.Sprite('heroTexture');
invisibleHero.visible = false;
```
[Back to top](#top)

---

#### .width
Holds the width in pixels of the Sprite object. The Sprite inherits its width value from the texture during construction.  If this fails, the width value remains `0` and may have to be set manually.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
var heroWidth = hero.width;
```

[Back to top](#top)

---

#### .x
Holds the value of the Sprite's global x coordinate.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.x = 500;
```

[Back to top](#top)

---
#### .y
Holds the value of the Sprite's global y coordinate.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.y = 300;
```

[Back to top](#top)

---

#### .z
Holds the value of the Sprite's z coordinate.  This can be used for sorting the order of Sprites.

##### Type
float

##### Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.z = 4;
```

[Back to top](#top)

---

### Instance Methods

#### .autoDraw(...)
This is the default method Sprites use to draw themselves onto the canvas.  This method is called automatically by the engine, unless `.draw` is overwritten.  This method should not be overwritten, and will usually not need to be called manually.

##### Syntax
```javascript
sprite.autoDraw(context2D: layer);
```

##### Parameters
- **layer** - *Required.* This is the context to which the Sprite should be drawn.

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.draw = hero.autoDraw; //Sets the sprite's draw function back to default

```

[Back to top](#top)

---
#### .centerHandle()
This method automatically sets the Sprite's handle to its center coordinates.

##### Syntax
```javascript
sprite.centerHandle();
```

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.centerHandle();
```

[Back to top](#top)

---
#### .draw(...)
This method is called automatically by the engine. By default, it refers to `.autoDraw`, but it can be overwritten for flexibility.

##### Syntax
```javascript
sprite.draw(context2D: layer);
```

##### Parameters
- **layer** - *Required.* This is the context to which the Sprite should be drawn.

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.draw = function(layer){
    if (this.width > 0)
    {
	this.autoDraw(layer);
    }
};

```

[Back to top](#top)

---

#### .drawBoundingBox(...)
This method draws a Sprite's bounding box.  This method should be called during a call to `.draw(...)` to work properly.

##### Syntax
```javascript
sprite.drawBoundingBox(context2D: layer, strokeStyle: strokeStyle, float: lineWidth);
```

##### Parameters
- **layer** - *Required.* This is the context to which the Sprite should be drawn.
- **strokeStyle** - *Required.* Describes the desired color, pattern, or gradient of the bounding box outline. Follows the same format as the `.strokeStyle` property of the 2D canvas context.
- **lineWidth** - *Required.* The desired line width of the bounding box.  Follows the same format as the `.lineWidth` property of the 2D canvas context.

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.draw = function(layer){
    this.autoDraw(layer);
    this.drawBoundingBox(layer);
};

```

[Back to top](#top)

---
#### .flipHorizontal()
This method flips the Sprite horizontally by multiplying its `.scale.x` property by `-1`.

##### Syntax
```javascript
sprite.flipHorizontal();
```

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.flipHorizontal();
```

[Back to top](#top)

---
#### .flipVertical()
This method flips the Sprite vertically by multiplying its `.scale.y` property by `-1`.

##### Syntax
```javascript
sprite.flipVertical();
```

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.flipVertical();
```

[Back to top](#top)

---
#### .getScreenX()
Returns the Sprite's on-screen x-coordinate.

##### Syntax
```javascript
sprite.getScreenX();
```

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
var heroX = hero.getScreenX();
```

[Back to top](#top)

---
#### .getScreenY()
Returns the Sprite's on-screen y-coordinate.

##### Syntax
```javascript
sprite.getScreenY();
```

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
var heroY = hero.getScreenY();
```

[Back to top](#top)

---
#### .getVertices()
Returns a two-dimensional array containing the Sprite's vertices.

##### Syntax
```javascript
sprite.getVertices();
```

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
var heroVerts = hero.getVertices();
var heroX0 = heroVerts[0][0];
var heroY0 = heroVerts[0][1];
var heroX2 = heroVerts[2][0];
```

[Back to top](#top)

---
#### .getX()
Returns the Sprite's global x-coordinate.

##### Syntax
```javascript
sprite.getX();
```

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
var heroWorldX = hero.getX();
```

[Back to top](#top)

---
#### .getY()
Returns the Sprite's global y-coordinate.

##### Syntax
```javascript
sprite.getY();
```

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
var heroWorldY = hero.getY();
```

[Back to top](#top)

---
#### .handleClick(...)
This method tests whether a mouse click has landed on a non-transparent pixel of the Sprite.  If the method determines that the Sprite has been clicked, it calls the Sprite's `.onClick(...)` method.  The method will not do anything if the Sprite's `.isClickable` property has been set to `false`.  This method should not be called manually.

##### Syntax
```javascript
sprite.handleClick(float: mouseX, float: mouseY, event: e);
```
##### Parameters
- **mouseX** - *Required.* The x-coordinate of the mouse click.
- **mouseY** - *Required.* The y-coordinate of the mouse click.
- **e** - *Required.* The mouse event associated with the mouse click.

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.handleClick(20,30,e);
```

[Back to top](#top)

---
#### .isClickedPrecise(...)
This method returns `true` if the supplied coordinates land on a non-transparent pixel within the Sprite.  Can be called manually to test if any part of the Sprite is occupying a specific screen coordinate.

##### Syntax
```javascript
sprite.isClickedPrecise(float: mouseX, float: mouseY);
```
##### Parameters
- **mouseX** - *Required.* The x-coordinate to test.
- **mouseY** - *Required.* The y-coordinate to test.


##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
var isHeroTouchingOrigin = hero.isClickedPrecise(0,0);
```

[Back to top](#top)

---
#### .multiplyScale(...)
This method multiplies the Sprite's `.scale.x` and `.scale.y` by the supplied factor.

##### Syntax
```javascript
sprite.multiplyScale(float: scalar);
```
##### Parameters
- **mouseX** - *Required.* The number by which to multiply the Sprite's scale.


##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.multiplyScale(0.3);
```

[Back to top](#top)

---
#### .onClick(...)
This method is called if the Sprite determines it has been clicked on.  This method must be overwritten with the appropriate function.

##### Syntax
```javascript
sprite.onClick(float: mouseX, float: mouseY, event: e);
```
##### Parameters
- **mouseX** - *Optional.* The x-coordinate of the mouse click.
- **mouseY** - *Optional.* The y-coordinate of the mouse click.
- **e** - *Optional.* The associated mouse event.

##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.onClick = function(mouseX, mouseY, e){
    if (mouseX < 500)
    {
	this.x += 10;
    }
    else {
	alert("I can't move!");
    {
}
```

[Back to top](#top)

---
#### .pushPosition(...)
This method overwrites the supplied object's position with the Sprite's position.

##### Syntax
```javascript
sprite.pushPosition(object: obj, bool: pushOffset);
```
##### Parameters
- **obj** - *Required.* The object to which the Sprite's position should be pushed.
- **pushOffset** - *Optional.* Controls whether the supplied object should also inherit the Sprite's offset values.


##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
var hat = new L.objects.Sprite('hatTexture');
hero.pushPosition(hat, false);
```

[Back to top](#top)

---
#### .setHandle(...)
This method sets the Sprite's handle to the supplied coordinates.  Setting `x` and `y` to `0` sets the handle at the top-left corner of the Sprite.

##### Syntax
```javascript
sprite.setHandle(float: x, float: y);
```
##### Parameters
- **x** - *Required.* The desired x-coordinate of the handle.
- **y** - *Required.* The desired y-coordinate of the handle.


##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.setHandle(0, 30);
```

[Back to top](#top)

---
#### .setScale(...)
This method sets the Sprite's `scale.x` and `scale.y` properties to the supplied number.

##### Syntax
```javascript
sprite.setScale(float: scale);
```
##### Parameters
- **scale** - *Required.* The desired scale of the Sprite.


##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.setScale(1.5);
```

[Back to top](#top)

---
#### .update(...)
This method is called once per frame.  It must be overwritten with an appropriate function.

##### Syntax
```javascript
sprite.update(float: dt);
```
##### Parameters
- **dt** - *Required.* The number of seconds that have passed since the last frame.


##### Example

```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.update = function(dt) {
    this.x += 30*dt; //Move right 30 pixels per second
    this.y += 4*dt; //Move down 4 pixels per second.
}
```

[Back to top](#top)

---