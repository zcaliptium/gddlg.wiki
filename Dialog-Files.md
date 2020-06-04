## Description
Dialog Files are simple JSON configs used to store dialog definitions.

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