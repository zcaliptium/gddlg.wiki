File: ``GDDlg_DialogDB.gd``  

## Description
**Dialog Database** is a singleton entity that stores all the **Data** needed to have dialogs operational.

## Runtime Data
There are **four registries** used to store such data:
 * Dialog definitions;
 * Conditions;
 * Dialog Attributes;
 * Option Attributes.

## Loading Modes
The data can be loaded in two modes. It depends on option "Load On Ready" at "Project Settings -> Plugin Settings -> GDDlg". When checkbox enabled then data loading will be called from ``_ready`` method of ``GDDlg_DialogDB``.