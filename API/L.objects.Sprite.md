- L.objects.Sprite(...)
  - Instance Properties
    - .alpha
    - .angle
    - .center.x
    - .center.y
    - .handle.x
    - .handle.y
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
- **options** - *Experimental* This object can contain properties you wish to have applied to the Sprite during construction.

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

