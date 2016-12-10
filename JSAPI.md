All the functions can be called with an **Arbitrary number of parameters**.

### sendResponse(Object);

The sendResponse function is called from the mandatory render() function of custom class. The function sends an object/s for rendering. This happens at the application initialization.

The Object structure is following:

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

### sendAsyncResponse(Object);

The sent Object is printed out in the applications console. This can by any object.

### registerObject(string);

### addUIElement(Object);

### updateUIElement(Object);

### deleteUIElement(Object);

### destroy(string);