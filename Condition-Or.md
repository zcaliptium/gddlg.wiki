File: ``GDDlg_ConditionOr.gd``  
Registry name: ``or``

## Description
Condition will pass if **any of** child conditions will pass.

## Truth Table
| A | B | Out |
|---|---|-----|
| 0 | 0 |  0  |
| 0 | 1 |  1  |
| 1 | 0 |  1  |
| 1 | 1 |  1  |

## Example
```json
{
  "type": "or",
  "values": [
	{
	  "type": "false"
	},
	{
	  "type": "true"
	}
  ]
}
```