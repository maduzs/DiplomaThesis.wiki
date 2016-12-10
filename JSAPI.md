All the functions can be called with an **Arbitrary number of parameters**.

### sendResponse(Object);

The sendResponse function is called from the mandatory render() function of custom class. The function sends an object/s for rendering. This happens at the application initialization.

The Object structure is following:
``` 
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "uiElements": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {}
      }
    }
  },
  "required": [
    "uiElements"
  ]
} 
``` 

The required "uiElements" field must be a valid UI Element object ([Button](https://github.com/maduzs/DiplomaThesis/wiki/Button), [Label](https://github.com/maduzs/DiplomaThesis/wiki/Label), [TextField](https://github.com/maduzs/DiplomaThesis/wiki/TextField), [TextView](https://github.com/maduzs/DiplomaThesis/wiki/TextView)).

### sendAsyncResponse(Object);

The sent Object is printed out in the applications console. This can by any object.

### registerObject(string);

The registerObject function is called at the initialization, when a custom class is registered into the context. The string value **must be identical**, as the **object name** in window object.

Example:
``` 
class JS { }
window.js = new JS()
JS_COMMUNICATOR.registerObject("js")
``` 

### addUIElement(Object);
The addUIElement function sends objects to be added and rendered into the application
The Object structure is the same as the object in **sendResponse **function mentioned above.

### updateUIElement(Object);

### deleteUIElement(Object);

### destroy(string);