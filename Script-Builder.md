## Script Builder

## Note: Only available in with-viewer version of the editor.

Script Builder is a powerful tool which allows creating Lua scripts for Spellforce via visual editor. These scripts include NPC logic, cutscenes, AI behavior and game state manipulation. You can access it using option Special -> Script Builder.

## Overview

The GUI editor is composed from these elements:

-Menu bar: Contains general type options for project, platforms, scripts

-Element category bar: Contains categories of elements available to build scripts with

-Element list: Contains all available elements from selected category

-Script/dialog panel: Main element of the editor, you edit your scripts from here

-Platform list: More on it below

-Script list: More on it below

-Script info panel: Information about currently selected script

## Project structure

A project consists of one or more platforms, and each platform is a collection of scripts. Each platform is standalone and does not depend on other platforms to function correctly.

## General usage

Platform list contains all platforms available in the project. If it's empty, simply create a new platform through Project -> Create new platform. Similarly, script list contains all scripts available on selected platform. Selecting a script opens a new tab in script panel. You should see a root control there. Selecting it will allow you to add new elements to it by selecting them from the element list. Any control which is a group of controls has this functionality - select it, then select an element from the list, and it will appear in the control.

After you're done with your scripts, you can save your project. Projects made in this editor have extension .luap, and only this extension is accepted when loading a project.

To convert a script to its Lua representation, select Script -> Preview Active Script. {todo: allow exporting of a script/project}

## More info

Each platform which is associated with a map should be named PXXX, where XXX is platform number (for example, Greyfell platform ID is 63, so the platform is named P63). Not sticking to this convention might break things in game.

Each script has a type assigned to it. To see more, go to {Script types}.

Each category contains elements of different types. To see more, go to {tabs...}.