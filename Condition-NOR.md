File: ``GDDlg_ConditionNor.gd``  
Registry name: ``nor``

## Description
``NOR`` stands for ``NOT OR``. So it returns inverted result of ``OR`` condition.  
Returns ``TRUE`` if **all** child conditions are ``FALSE``.

## Truth Table
| A | B | Out |
|---|---|-----|
| 0 | 0 |  1  |
| 0 | 1 |  0  |
| 1 | 0 |  0  |
| 1 | 1 |  0  |

## Example
```json
{
  "type": "nor",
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