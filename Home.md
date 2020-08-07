Welcome to the **GDDlg** wiki!

## Description
**GDDlg** (Godot Dialog) - appears to be data-driven core solution for the dialog system. It tries to be generic as possible so it has nothing about dialog GUIs.

## Features:
 - 100% written in GDScript;
 - Lightweight solution;
   - Small set of scripts;
   - No extra dependencies;
 - [Dialog Database][dialog_db];
 - Data-driven;
   - Built-in JSON parser for [Dialog Definitions][dialog_definition];
   - See [Dialog File][dialog_file] for example;
 - Conditions system;
   - Has constants (True & False);
   - Has basic Logic Operators (see corresponding section at sidebar --->);
   - Allows making custom conditions with scripts;

## Installation
1. Create ``addons/`` folder at your project root.
2. Clone repository into that folder to have ``addons/gddlg/``.
   - If your project uses Git too then you can add this project as **submodule**.
3. Enable plugin at ``Project Setttings -> Plugins`` menu.
4. You should specify at least one path with dialog JSONs.
    - Go to ``Project Settings -> General``.
    - Find ``Plugin Settings -> Gddlg``.
    - Add path. For example: ``res://assets/data/dialogs/``
5. Congrats! You can use it. Feel free to integrate into your mechanics.

## Check the right sidebar! There are links to different pages! -->

[dialog_definition]: https://github.com/zcaliptium/gddlg/wiki/Dialog-Definition
[dialog_file]: https://github.com/zcaliptium/gddlg/wiki/Dialog-File
[dialog_db]: https://github.com/zcaliptium/gddlg/wiki/Dialog-Database