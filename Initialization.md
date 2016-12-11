To register a custom object to the JavaScript context, the created class must be registered into the **window** object. 

The newly registered window object name is than sent as a string to the JSAPI, calling the **registerObject()** function.
  
Example of object registration:

```
class JS { }
window.js = new JS()

JS_COMMUNICATOR.registerObject("js")
```

**Arbitrary** number of parameters, representing the classes can be registered in one call, example:

```
JS_COMMUNICATOR.registerObject("js", "js2", "js3")
```

In order to succesfully register an object, the object must have a required **render()** function, which sends an array of UI objects to JSAPI, calling the **sendResponse()** function.

```
render(){
   var render = {
      uiElements : [this.button1, this.button2]
    };

   JS_COMMUNICATOR.sendResponse(render);
}
```