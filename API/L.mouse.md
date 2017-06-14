- [L.mouse](#lmouse)
  - [Properties](#properties)
    - [.buttons](#buttons)
    - [.touchEnabled](#touchenabled)
    - [.x](#x)
    - [.y](#y)
  - [Functions](#functions)
    - [.reset()](#reset)
    - [.handleClick(...)](#handleclick)
    - [.setMouseCoords(...)](#setmousecoords)
    - [.setupEventListeners()](#setupeventlisteners)

### L.mouse
This namespace holds properties and functions related to mouse and touch input.

### Properties

#### .buttons

An array which holds the state of the mouse buttons.  Element 0 is the left mouse button, 1 is the middle, and 2 is the right.  Each button has three properties:
- **.name** - The name of the button
- **.isDown** - A boolean specifying whether the button is pressed
- **.lastDown** - An object containing the screen coordinates of the last mouseDown event at .x and .y.
Functions for querying the mouse state are a planned feature.

##### Type
array

##### Example
```javascript
var isLeftButtonDown = L.mouse.buttons[0].isDown;
var xAtButtonPress = L.mouse.buttons[0].lastDown.x;
```

[Back to top](#top)

---

#### .touchEnabled

A boolean specifying whether touch input has been detected by the engine.  Can be overridden by the user, but may have unexpected side-effects.

##### Type
boolean

##### Example
```javascript
var canTouch = L.mouse.touchEnabled;
```

[Back to top](#top)

---

#### .x

The last detected screen X coordinate of the mouse or touch pointer.  It is updated on every mouse or touch event, including movement.  Can be useful in configuring mouseOver effects.

##### Type
int

##### Example
```javascript
var currentXPosition = L.mouse.x;
```

[Back to top](#top)

---

#### .y

The last detected screen y coordinate of the mouse or touch pointer.  It is updated on every mouse or touch event, including movement.  Can be useful in configuring mouseOver effects.

##### Type
int

##### Example
```javascript
var currentYPosition = L.mouse.y;
```

[Back to top](#top)

---

### Functions

#### .reset()

Resets the mouse state, lifting all buttons.

##### Syntax
```javascript
L.mouse.reset();
```

##### Example

```javascript
window.addEventListener('blur',function(L.mouse.reset()));
```

[Back to top](#top)

---

#### .handleClick(...)
This functions is called by the engine on every mouse click event.  It calculates the position relative to the canvas, updates the mouse state, and then calls the current scene's .handleClick(...) method.  You should not need to use this function unless you mean to simulate mouse events.

##### Syntax
```javascript
L.mouse.handleClick(event: e);
```

##### Parameters
- **e** - *Required.* The mouse event.


##### Example

```javascript
L.mouse.handleClick(mouseEvent);
```

[Back to top](#top)

---

#### .setMouseCoords(...)
This functions takes an event and updates the .x and y. properties of the mouse object.  You should not need to use this function unless you mean to simulate mouse events.

##### Syntax
```javascript
L.mouse.setMouseCoords(event: e);
```

##### Parameters
- **e** - *Required.* The mouse event.


##### Example

```javascript
L.mouse.setMouseCoords(mouseEvent);
```

[Back to top](#top)

---

#### .setupEventListeners()
This functions sets up the event listeners for mouse and touch input.  You should not need to call this function.

##### Syntax
```javascript
L.mouse.setupEventListeners();
```

[Back to top](#top)

---