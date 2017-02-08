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
new L.objects.Sprite(string: name);
```

#####Parameters
- **name** - *Required.* The name of the Sprite object.

#####Example
```javascript
var heroPlayer = new L.objects.Sprite('Hero');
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
hero.angle = Math.PI / 2; //Rotates the hero by 90 degrees
```

[Back to top](#top)

---

