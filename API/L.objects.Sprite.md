- [L.objects.Sprite(...)](#lobjectssprite)
  - [Instance Properties](#instance-properties)
    - [.alpha](#alpha)
    - [.angle](#angle)
    - [.center.x](#centerx)
    - [.center.y](#centery)
    - [.handle.x](#handlex)
    - [.handle.y](#handley)
    - .height
    - .isClickable
    - .onClick
    - .offset.x
    - .offset.y
    - .scale.x
    - .scale.y
    - .texture
    - .visible
    - .width
    - .x
    - .y
    - .z
  - Instance Methods
    - .autoDraw(...)
    - .centerHandle()
    - .draw(...)
    - .drawBoundingBox(...)
    - .flipHorizontal(...)
    - .flipVertical(...)
    - .getScreenX()
    - .getScreenY()
    - .getVertices()
    - .getX()
    - .getY()
    - .handleClick(...)
    - .isClickedPrecise(...)
    - .multiplyScale(...)
    - .pushPosition(...)
    - .setHandle(...)
    - .setScale(...)
    - .update(...)

---

###L.objects.Sprite(...)
Creates a new Sprite instance.  A Sprite is a game object that can be represented with an image, such as characters, scenery, and backgrounds.  Sprite objects are made visible and interactive by adding them to one of a Scene's Layers.

#####Syntax
```javascript
new L.objects.Sprite(string: textureName, object: options);
```

#####Parameters
- **textureName** - *Required.* The name of the Sprite's desired texture.
- **options** - *Optional.* This object can contain properties you wish to have applied to the Sprite during construction.

#####Example
```javascript
var heroPlayer = new L.objects.Sprite('heroTexture',{x:100;y:200});
```

[Back to top](#top)

---

###Instance Properties

###.alpha

Holds the alpha value of the Sprite object.  Can accept any value between '0' and '1.0'. The default value of `1.0` makes the Sprite fully opaque, while an alpha value of `0` renders the Sprite fully transparent.

#####Type
float

#####Example
```javascript
var cloud = new L.objects.Sprite('cloudTexture');
cloud.alpha  = 0.8;
```

[Back to top](#top)

---

####.angle
Hold's the Sprite's angle.  The angle value is expressed in Radians.

#####Type
float

#####Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.angle = Math.PI / 2; //Rotates the hero by 90 degrees
```

[Back to top](#top)

---

####.center.x
*Read-only.* Returns the x coordinate of the Sprite's center.

#####Type
float

#####Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
var heroCenterX = hero.center.x;
```

[Back to top](#top)

---

####.center.y
*Read-only.* Returns the y coordinate of the Sprite's center.

#####Type
float

#####Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
var heroCenterY = hero.center.y;
```

[Back to top](#top)

---

####.handle.x
Holds the x-coordinate of the Sprite's handle.  This is the location by which the sprite is "held".  The default value is `0`.

#####Type
float

#####Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.handle.x = hero.center.x; //Centers the x-coordinate of the Sprite's handle
```

[Back to top](#top)

---

####.handle.y
Holds the y-coordinate of the Sprite's handle.  This is the location by which the sprite is "held".  The default value is `0`.

#####Type
float

#####Example
```javascript
var hero = new L.objects.Sprite('heroTexture');
hero.handle.y = hero.center.y; //Centers the y-coordinate of the Sprite's handle
```