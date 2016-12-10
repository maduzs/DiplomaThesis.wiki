## ObjectType
For textField recognition, the field **"objectType"** must have a value of : **"textField"**.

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
      }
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
        }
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
  }
}
```