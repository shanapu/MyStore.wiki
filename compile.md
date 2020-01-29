# Compile guide

In this tutorial, I try so "noob-like" as I can, to explain how to compile MyStore plugins.
This guide is for beginner which never compiled a "greater" plugin before. 

Advanced users can skip this guide or read it for fun.

## Prerequisites
Basic knowledgein handling a windows pc, drag&drop, using a web browser, unpacking archives are basic requirements. Using a texteditor is optional. :smirk:

* windows PC
* _optional:a texteditor like [SPEdit](https://forums.alliedmods.net/showthread.php?t=259917), [Sublime Text](https://www.sublimetext.com/3) or [Notepad++](https://notepad-plus-plus.org/)._

## Download files and prepare environment

1. Download the [sourcemod release for windows](https://www.sourcemod.net/downloads.php?branch=stable) to your PC (even when your server runs Linux. Your PC is windows).
1. Extract the .zip to a new folder. In this example `C:\mys-sourcemod`
1. Download the [source code of MyStore](https://github.com/shanapu/MyStore/archive/master.zip) to your PC
1. Open the .zip and copy the `\gameserver\addons` directory to your folder from step 2

### Make your optional changes
   * _Optional:_ Use the editor of your choice and make your edits in the sourcefiles at `C:\mys-sourcemod\addons\sourcemod\scripting\MyJailbreak` with your editor
   * Save your work

## Compile mystore scourefiles *.sp
1. Go to `C:\mys-sourcemod\addons\sourcemod\scripting` and mark all mystore files `mystore_*****.sp`  
1. Drag the marked files above the `compile.exe` and drop them
1. A console window shows up and all MyStore plugins will be compiled.
1. You will find your newly compiled files in: `C:\mys-sourcemod\addons\sourcemod\scripting\compiled`