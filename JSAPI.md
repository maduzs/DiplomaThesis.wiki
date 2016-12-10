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

The registerObject function is called at the initialization, when a custom class is registered into the context. The string value **must be identical** to the **object name** in window object.

Example:
``` 
class JS { }
window.js = new JS()
JS_COMMUNICATOR.registerObject("js")
``` 

### addUIElement(Object);
The addUIElement function sends objects to be added and rendered into the application
The Object structure is the same as the object in **sendResponse** function mentioned above.

Example of adding a Button: 
``` 
// we assume, this function is called on button tap, and the parameter is an UI object Button
addElement(param){
  var msg = { uiElements : [param] }
  JS_COMMUNICATOR.addUIElement(msg)
}
``` 
### updateUIElement(Object);
The updateUIElement function sends objects to be updated and rendered into the application.
The Object structure is the following:
``` 
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "uiElements": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "objectId": {
            "type": "integer"
          }
        },
        "required": [
          "objectId"
        ]
      }
    }
  },
  "required": [
    "uiElements"
  ]
}
``` 

The required **"objectId"** field specifies the identifier of the object, which will be updated. If additional fields are specified, they will be updated accordingly. It is **possible** to change the whole object to a **different type**.

Example of simple update. Update of the title and constraints field.
``` 
// we assume, this function is called on button tap, and the parameter is an UI object Button
updateElement(param){
  param.title = "myUpdatedTitle"
  param.constraints = [
    {anchor: "centerX", constant: 0},
    {anchor: "centerY", constant: 0},
    {anchor: "width", constant: 100},
    {anchor: "height", constant: 50},
  ]
  JS_COMMUNICATOR.updateUIElement(param)
}
``` 

Example of tranformation. Transformation of a Button into a Label.
``` 
// we assume, that this function is called on button tap, the parameter is an UI object Button, and the label1 exists
updateElement(param){
  param = this.label1
  param.text = "transformedButton"
  param.alpha = 0.5
  JS_COMMUNICATOR.updateUIElement(param)
}

``` 

### deleteUIElement(Object);
The deleteUIElement function sends objects to be deleted. The Object parameter is an UI object. Numerous elements can be deleted. Each element for deletion occupied one argument of deleteUIElement function.

Example of deletion of 2 elements:
``` 
JS_COMMUNICATOR.deleteUIElement(this.button1, this.label1)
``` 

### destroy(string);
The destroy function removes the JavaScript class from context. The string value **must be identical** to the **object name** in window object and cannot be the same object, as the object, the function called from.

Example:
```
JS_COMMUNICATOR.destroy("js")
```