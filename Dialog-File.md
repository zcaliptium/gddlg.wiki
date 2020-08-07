## Description
**Dialog Files** are simple JSON configs used to represent dialogs. Should be stored at one of directories you specify in plugin settings. See [Dialog Definition][dialog_definition] to understand purpose of each field.

### Example
```json
{
  "id": "example_dialog",
  "attributes": {
    "text": "Hello dude, this is placeholder text!"
  },
  "options": [
    {
      "attributes": {
        "text": "True"
      },
      "conditions": [
        {
          "type": "true"
        }
      ]
    }
  ]
}
```

### Structure
```
<<Root Node>> {}
V
|--> id "dialog_identifier"
|--> attributes {}
     V
     ... each attribute (can be any json type) ...
|--> options []
     V
     ... <each option> {} ...
         V
         |--> attributes {}
         |    V 
         |    ... <each attribute> (can be any json type) ..
         |--> conditions []
              V
              ... <each condition> {} ...
                  V
                  |--> type "condition_type_id"
                  |--> ...other condition properties required for specified condition type...
```

[dialog_definition]: https://github.com/zcaliptium/gddlg/wiki/Dialog-Definition