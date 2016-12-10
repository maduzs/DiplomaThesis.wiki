## ObjectType
For button recognition, the field **"objectType"** must have a value of : **"button"**.

## OnClick Action
The field **"onClick"** represents the button action. The field **"params"** represents the parameters, which will be passed into the **onClick** function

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
        }
      }
    }
  }
}
```