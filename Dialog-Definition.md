File: ``GDDlg_DialogDefinition.gd``  

## Description
Some kind of dialog template. All of these templates stored at [Dialog Database][dialog_db].

It has such fields:
 - Identifier (String);
 - Attributes (Dictionary);
 - Options (Array).

It has JSON representation - see [Dialog File][dialog_file].

### Identifier
Unique **String** that used to refer dialog at [Dialog Database][dialog_db]. Should NOT be altered anyhow by your code it should be same as key-string used at database.

### Dialog Attributes
Set of **constants** related to specific dialog. It lays on your own that attributes you will have. For example you can make attribute named ``text`` and store there text that will be shown to player in a dialog box.

### Dialog Options
Simply - answers available for specific dialog.

[dialog_file]: https://github.com/zcaliptium/gddlg/wiki/Dialog-File
[dialog_db]: https://github.com/zcaliptium/gddlg/wiki/Dialog-Database