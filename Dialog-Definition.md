File: ``GDDlg_DialogDefinition.gd``  

## Description
Some kind of dialog template. It has JSON representation - see [Dialog File][dialog_file].

It has such fields:
 - Identifier (String);
 - Attributes (Dictionary);
 - Options (Array).

### Identifier
Unique string that used to refer dialog at DialogDB.

### Dialog Attributes
Some constants related to specific dialog. It lays on your own that attributes you will have. For example you can make attribute named ``text`` and store there text that will be shown to player in a dialog box.

### Dialog Options
Answers available for specific dialog.

[dialog_file]: https://github.com/zcaliptium/gddlg/wiki/Dialog-File