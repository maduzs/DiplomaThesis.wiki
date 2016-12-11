## ObjectType
For textField recognition, the field **"objectType"** must have a value of : **"textField"**.

## Text alignment
Accepted string values are: 
* center
* left
* right
* natural
* justified

More information in Apple's documentation: [NSTextAlignment](https://developer.apple.com/reference/uikit/nstextalignment)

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


## JSON schema of TextField:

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
    "text": {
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
          "constant",
          "toObjectId"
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
    "textAlignment": {
      "type": "string"
    }
  },
  "anyOf": [
     {"required" : ["frame"] },
     {"required" : ["constraints"] }
  ],
  "required": [
    "objectId",
    "objectType",
    "text",
    "frame",
    "constraints"
  ]
}
```