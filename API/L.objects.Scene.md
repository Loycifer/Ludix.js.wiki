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

###Properties

####.bgFill