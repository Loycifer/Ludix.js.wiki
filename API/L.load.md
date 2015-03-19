- L.load
  - .audio(...)
  - .base64Texture(...)
  - .texture(...)

####L.load

####.audio(...)

####.base64Texture(...)

####.texture(...)
This function loads image files into the engines resource pool.  This function only checks the specified 'resources/textures' folder.  The preferred image format tends to be .png, but all web-compatible image formats can be used.

#####Syntax
```javascript
L.load.texture(string: fileName[, string: textureName);
```

#####Parameters
- **fileName** - *Required.* The name of the image file to load. This can contain path information if the image is in a subfolder.
= **textureName** - *Optional.*  A name by which to refer to the texture from within the engine. If no name is supplied, the name becomes the filename sans the extension.  It is recommended that you enter your own textureName.

#####Example

```javascript
L.load.texture('castle_door.png','Castle Door');
L.load.texture('xqRF45.png','Dandelion');

```

[Back to top](#top)

---