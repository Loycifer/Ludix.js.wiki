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

Holds the color or fill style of the scene's background.  Can accept all types of values that canvas context.fillStyle will accept.  Default value is `'blueviolet'`.

#####Type
string | gradient | pattern

#####Example
```javascript
titleScene.bgFill = "#000000";
```

[Back to top](#top)

---

####.camera
Holds the scene's active camera object.

#####Type
object | L.objects.Camera

#####Example
```javascript
titleScene.camera.x += 10;
```

[Back to top](#top)

---

####.keymap
Holds the scene's active keymap object.  New scenes are instantiated with a new keymap attached.

#####Type
object | L.keyboard.Keymap

#####Example
```javascript
titleScene.keymap.bindKey('up', 'keydown', movePlayerUp);
```

[Back to top](#top)

---

####.layerOrder
An array of strings which specifies in what order a scene's layers should be updated and rendered.  By default, layer names are appended to the end of the array when a layer is added to a scene.

#####Type
array\[string\]

#####Example
