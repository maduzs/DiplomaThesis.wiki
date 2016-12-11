## ObjectType
For button recognition, the field **"objectType"** must have a value of : **"button"**.

## OnClick Action
The field **"onClick"** represents the button action. The field **"params"** represents the parameters, which will be passed into the **onClick** function

The **"onClick"** field specifies the function name, which will be evaluated when the button is tapped. Apart from function name, a class name can also be specified, if the evaluation of another classes function is desired.

The **"params"** field represent the specified parameters, which will be sent to the **"onClick"** function. Parameter can be **any object**, including UI elements.

Example:
``` 
onClick : "evaluate"
params : ["test", 10, this.button1]
``` 

Will evaluate the function
``` 
evaluate(param1, param2, param3) {  }
``` 

Class example:
``` 
onClick : "js2.evaluateInAnotherClass"
params : ["test", 10, this.button1]
``` 

Will evaluate the function of class **js2**
``` 
class JS2 {
  evaluateInAnotherClass(param1, param2, param3) {  }
}
``` 
**js2** has to exist in a context in a window object

## Color and Alpha format
The fields: **"textColor"** and **"backgroundColor"** have o format of RGBA in an array, example:` [255,255,255,1]`

The field: **"alpha"** can have a range from `0` to `1`

## Constraints
Constraints are defined as an array of objects.

Constraints can be set either relative to the screen, or relative to another element. The elementId must be specified for field **"toObjectId"**.

Allowed string values for field **"anchor"** :
* bottom
* top
* left
* right
* centerX
* centerY
* width
* height
* leading
* trailing

The **"anchor"** constraint type is set according to the **"constant"** field value.

More information in Apple's documentation: [Auto Layout](https://developer.apple.com/library/content/documentation/UserExperience/Conceptual/AutolayoutPG/ProgrammaticallyCreatingConstraints.html) and in [Auto Layout Guide](https://developer.apple.com/library/content/documentation/UserExperience/Conceptual/AutolayoutPG/WorkingwithConstraintsinInterfaceBuidler.html)
## JSON schema of button:
``` 
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "objectId": {
      "type": "integer"
    },
    "objectType": {
      "type": "string"
    },
    "alpha": {
      "type": "number"
    },
    "title": {
      "type": "string"
    },
    "frame": {
      "type": "object",
      "properties": {
        "x": {
          "type": "integer"
        },
        "y": {
          "type": "integer"
        },
        "width": {
          "type": "integer"
        },
        "height": {
          "type": "integer"
        }
      },
      "required": [
        "x",
        "y",
        "width",
        "height"
      ]
    },
    "constraints": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "anchor": {
            "type": "string"
          },
          "constant": {
            "type": "integer"
          },
          "toObjectId": {
            "type": "integer"
          }
        },
        "required": [
          "anchor",
          "constant"
        ]
      }
    },
    "textColor": {
      "type": "array",
      "items": {
        "type": "integer"
      }
    },
    "backgroundColor": {
      "type": "array",
      "items": {
        "type": "integer"
      }
    },
    "onClick": {
      "type": "string"
    },
    "params": {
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
  "anyOf": [
     {"required" : ["frame"] },
     {"required" : ["constraints"] }
  ],
  "required": [
    "objectId",
    "objectType",
    "title",
    "onClick",
    "params"
  ]
}
```