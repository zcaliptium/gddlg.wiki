## Description
**Dialog Files** are simple JSON configs used to represent dialogs. Should be stored at one of directories you specify in plugin settings. See [Dialog Definition][dialog_definition] to understand purpose of each field.

### Structure
```
Root Node {}
V
|--> id ""
|--> attributes {}
     V
     ... every attribute can be any type ...
|--> options []
     V
     ... every option is {} ...
```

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

[dialog_definition]: https://github.com/zcaliptium/gddlg/wiki/Dialog-Definition