- [L.objects.Scene(...)](#lobjectsscene)
  - [Instance Properties](#instance-properties)
    - [.activeLayer](#activelayer)
    - [.bgFill](#bgfill)
    - [.camera](#camera)
    - [.keymap](#keymap)
    - [.layerOrder](#layerorder)
    - [.layers](#layers)
    - [.motionBlur](#motionblur)
    - [.name](#name)
  - [Instance Methods](#instance-methods)
    - [.addLayerObject(...)](#addlayerobject)
    - [.addObjectToLayer(...)](#addobjecttolayer)
    - [.autoDraw()](#autodraw)
    - [.autoUpdate(...)](#autoupdate)
    - [.draw()](#draw)
    - [.handleClick(...)](#handleclick)
    - [.newLayer(...)](#newlayer)
    - [.setScene()](#setscene)
    - [.update(...)](#update)

---

### L.objects.Scene(...)
Creates a new Scene instance.  The Scene is the most basic building block of the engine.  Each scene can contain multiple layers, while each layer can contain multiple game objects.

##### Syntax
```javascript
new L.objects.Scene(string: name);
```

##### Parameters
- **name** - *Required.* The name of the scene object.

##### Example
```javascript
var titleScene = new L.objects.Scene('title');

```

[Back to top](#top)

---

### Instance Properties

#### .bgFill

Holds the color or fill style of the scene's background.  Can accept all types of values that canvas context.fillStyle will accept.  Default value is `'blueviolet'`.

##### Type
string | gradient | pattern

##### Example
```javascript
scene.bgFill = "#000000";
```

[Back to top](#top)

---

#### .camera
Holds the scene's active camera object.

##### Type
object | L.objects.Camera

##### Example
```javascript
scene.camera.x += 10;
```

[Back to top](#top)

---

#### .keymap
Holds the scene's active keymap object.  New scenes are instantiated with a new keymap attached.

##### Type
object | L.keyboard.Keymap

##### Example
```javascript
scene.keymap.bindKey('up', 'keydown', movePlayerUp);
```

[Back to top](#top)

---

#### .layerOrder
An array of strings which specifies in what order a scene's layers should be updated and rendered.  By default, layer names are appended to the end of the array when a layer is added to a scene.

##### Type
array\[string\]

##### Example

```javascript
scene.layerOrder = ['background', 'players', 'effects', 'HUD'];
```

[Back to top](#top)

---

#### .layers
An object containing a scene's layer objects.  New layers can be added with method .newLayer(...), and existing layers can be added with method .addLayerObject(...).  Layers can be accessed by using the layer's name as a key in the .layers object.

##### Type
object

##### Example

```javascript
var backgroundLayer = scene.layers.background;
or
var backgroundLayer = scene.layers['background'];
```

[Back to top](#top)

---

#### .motionBlur
A number between 0 and 1 representing the opacity of each frame.  Lower numbers result in more motion blur.  Values below 0.5 may cause permanent trails and strange screen artifacts.

##### Type
float

##### Example

```javascript
scene.motionBlur = 0.8;
```

[Back to top](#top)

---

#### .name
Holds the name of the scene instance.  This name is used to refer to the scene in the .layers and .layerOrder properties.  Changing this value after instantiation is not recommended.

##### Type
string

##### Example

```javascript
var sceneName = scene.name;
```

[Back to top](#top)

---

### Instance Methods

#### .addLayerObject(...)
Adds an existing layer object to a scene.  This is useful if you have layers such as HUDS which should appear in multiple scenes.

##### Syntax
```javascript
scene.addLayerObject(object: layer);
```

##### Parameters
- **layer** - *Required.* The layer object you wish to add to the scene.

##### Example

```javascript
var HUDLayer = new L.objects.Layer('HUDLayer');
scene.addLayerObject(HUDLayer);

```

[Back to top](#top)

---

#### .addObjectToLayer(...)
Add a game object to one of the Scene's layers.  Behaviour is identical to the Layer object's .addObject method.

##### Syntax
```javascript
scene.addObjectToLayer(object: gameOject, string: layerName);
```

##### Parameters
- **gameObject** - *Required.* The object you wish to add to the layer.
- **layerName** - *Required.* The name of the layer you wish to add to.

##### Example

```javascript
scene.addObjectToLayer(someObject, 'background');

```

[Back to top](#top)

---

#### .autoDraw(...)
This method is called by the engine when no .draw(...) method has been specified.  Overwriting this method is not recommended.

##### Syntax
```javascript
scene.autoDraw();
```

##### Example

```javascript
scene.autoDraw(L.system.bufferContext[0]);

```

[Back to top](#top)

---

#### .autoUpdate(...)
This method is called by the engine when no .update(...) method has been specified.  Overwriting this method is not recommended.

##### Syntax
```javascript
scene.autoUpdate(float: dt);
```

##### Parameters
- **dt** - *Required.* This argument holds the current frame's delta time value.

##### Example

```javascript
scene.autoUpdate(L.system.dt);

```

[Back to top](#top)

---

#### .draw()
This method is called by the engine.  By default, the .draw() method points to the autoDraw(...) method.  Overwriting this method should not be necessary.

##### Syntax
```javascript
scene.draw();
```

##### Example

```javascript
scene.draw = function() {
//custom draw code
};

```

[Back to top](#top)

---


#### .handleClick(...)
This method is called by the engine when a mouse or touch event fires.

##### Syntax
```javascript
scene.handleClick(float: mouseX, float: mouseY, event: e);
```

##### Parameters
- **mouseX** - *Required.* The screen X position of the mouse event.
- **mouseY** - *Required.* The screen Y position of the mouse event.
- **e** - *Required.* The mouse event.


##### Example

```javascript
scene.handleClick(100,50,e);
```

[Back to top](#top)

---

#### .newLayer(...)
Creates a new layer and adds it to the scene.

##### Syntax
```javascript
scene.newLayer(string: name);
```

##### Parameters
- **name** - *Required.* The name of the layer.


##### Example

```javascript
var skyLayer = scene.newLayer('sky');
```

[Back to top](#top)

---

#### .setScene()
Instructs the engine to switch to this scene before the next frame.  This is the most visually stable way of switching scenes.  Use this instead of setting L.system.currentScene directly.

##### Syntax
```javascript
scene.setScene();
```

##### Example

```javascript
if (condition === met)
{
    scene.setScene();
}
```

[Back to top](#top)

---

#### .update(...)
This method is called by the engine.  By default, this method points to the .autoUpdate(...) method.

##### Syntax
```javascript
scene.update(float: dt);
```

##### Parameters
- **dt** - *Required.* This argument holds the current frame's delta time value.

##### Example

```javascript
scene.update = function(dt)
{
    this.timePassed += dt;
    this.autoUpdate(dt);
};

```

[Back to top](#top)

---