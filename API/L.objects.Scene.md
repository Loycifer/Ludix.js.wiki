- [L.objects.Scene(...)](#lobjectsscene)
  - Properties
    - .activeLayer
    - .bgFill
    - .camera
    - .keymap
    - .layerOrder
    - .layers
    - .motionBlur
    - .name
  - Methods
    - .addLayerObject(...)
    - .addObjectToLayer(...)
    - .autoDraw(...)
    - .autoUpdate(...)
    - .handleClick(...)
    - .newLayer(...)
    - .setScene()

---

####L.objects.Scene(...)
Creates a new Scene instance

#####Syntax
```javascript
new L.objects.Scene(string: name);
```

#####Parameters
- **name** - *Required.* The name of the scene object.

#####Example
```javascript
var titleScene = new L.objects.Scene('title');

```

[Back to top](#top)

---

###Properties

####.bgFill
#####string | gradient | pattern
Holds the color or fill style of the scene's background.  Default value is `'blueviolet'`.

#####Example
```javascript
titleScene.bgFill = "#000000";
```

[Back to top](#top)

---

####.camera
Holds the scene's active camera object.

#####Example
```javascript
titleScene.camera.x += 10;
```

[Back to top](#top)

---

####.keymap
Holds the scene's active keymap object.  New scenes are instantiated with a new keymap attached.

#####Example
```javascript
titleScene.keymap.bindKey('up', 'keydown', movePlayerUp);
```

[Back to top](#top)

---

####.layerOrder
