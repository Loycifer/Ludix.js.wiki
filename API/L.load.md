- [L.load](#lload)
  - [.audio(...)](#audio)
  - [.base64Texture(...)](#base64texture)
  - [.INIFile(...)](#inifile)
  - [.texture(...)](#texture)

### L.load
This namespace holds the functions used for loading image and audio resources.  Resources should be loaded during your game's .settings() function if they are needed at the start of the game.  For large games, you may choose to delay loading certain resources until needed, such as before specific levels or scenes.

[Back to top](#top)

---

#### .audio(...)
This function loads audio files into the engine's resource pool.  These files can then be used for sound effects and music.  This function only checks the specified 'resources/sounds' folder.  Currently, the engine looks for audio files of highest compatibility with the browser, choosing from *.ogg, *.m4a, and *.wav.  It is recommended that you have each audio file both in *.ogg and *.m4a format.  *.mp3 files are not supported for licensing reasons.  After loading, the texture can be accessed at L.sound['soundName'].

##### Syntax
```javascript
L.load.audio(string: fileName[, string: soundName]);
```

##### Parameters
- **fileName** - *Required.* The name of the audio file to load. The filename should *not* have a file extension, as the engine will automatically concatenate the most compatible extension to the file name.  Fallback file selection is a planned feature.  This can contain path information if the image is in a subfolder.
- **soundName** - *Optional.*  A name by which to refer to the audio buffer from within the engine. This name should be unique; if two audio files are loaded with the same soundName, the second will overwrite the first.  If no name is supplied, the name becomes the filename.  It is recommended that you enter your own soundName.

##### Example

```javascript
L.load.audio('field_01','FieldMusic Morning');

```

[Back to top](#top)

---

#### .base64Texture(...)
This function loads an image from a base 64 string.  Due to the nature of most web browsers, the onLoad event of base 64 texture may not behave properly.  Thus, it is recommended that when creating a Sprite from a base 64 texture, you should manually set the width, height, and handle position of the sprite.  After loading, the texture can be accessed at L.texture['textureName'].

##### Syntax
```javascript
L.load.base64Texture(string: base64file[, string: textureName]);
```

##### Parameters
- **base64file** - *Required.* The string representing the image file.  Currently, the string must include a meta-suffix, such as 'data:image/png;base64,abcdefghijk....'
- **textureName** - *Required.*  A name by which to refer to the texture from within the engine. This name should be unique; if two images are loaded with the same textureName, the second will overwrite the first.

##### Example

```javascript
L.load.base64Texture('data:image/png;base64,iVBORw0...KGgoAA','spaceship');
```

[Back to top](#top)

---

#### .INIFilfe(...)
This function loads .ini files into the engine's resource pool.  The contents of the .ini file are converted to a JavaScript object residing at `L.INI[nameSpace]`, where `nameSpace` is a string supplied to the function.  Supports .ini headers.  The file does not need to have the *.ini extension.

##### Syntax
```javascript
L.load.INIFile(string: fileName[, string: nameSpace]);
```

##### Parameters
- **fileName** - *Required.* The name of the image file to load. This can contain path information if the image is in a subfolder.
- **nameSpace** - *Required.*  A name by which to refer to the INI object.  This name should be unique.

##### Example

```javascript
L.load.INIFile('enemies.ini','enemyDatabase');
var cyclops = L.INI['enemyDatabase']['Cyclops'];

```

[Back to top](#top)

---
#### .texture(...)
This function loads image files into the engine's resource pool.  This function only checks the specified 'resources/textures' folder.  The preferred image format tends to be .png, but all web-compatible image formats can be used.  After loading, the texture can be accessed at L.texture['textureName'].

##### Syntax
```javascript
L.load.texture(string: fileName[, string: textureName]);
```

##### Parameters
- **fileName** - *Required.* The name of the image file to load. This can contain path information if the image is in a subfolder.
- **textureName** - *Optional.*  A name by which to refer to the texture from within the engine. This name should be unique; if two images are loaded with the same textureName, the second will overwrite the first.  If no name is supplied, the name becomes the filename sans the extension.  It is recommended that you enter your own textureName.

##### Example

```javascript
L.load.texture('castle_door.png','Castle Door');
L.load.texture('xqRF45.png','Dandelion');

```

[Back to top](#top)

---