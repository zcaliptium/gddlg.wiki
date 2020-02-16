File: ``GDDlg_ConditionAnd.gd``  
Registry name: ``and``

## Description
Condition will pass if all child conditions will pass.

## Truth Table
| A | B | Out |
|---|---|-----|
| 0 | 0 |  0  |
| 0 | 1 |  0  |
| 1 | 0 |  0  |
| 1 | 1 |  1  |

## Example
```json
{
  "type": "and",
  "values": [
	{
	  "type": "true"
	},
	{
	  "type": "true"
	}
  ]
}
```