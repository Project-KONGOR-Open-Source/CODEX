---
sidebar_position: 1
id: overview
title: Overview
description: Map Editor Overview
slug: ./overview
---

# Overview

In addition to the tools which you use with the mouse, the map editor has commands which read and change a map with exact values. A command does the same thing every time, and a script or a program can send it, so you can automate your edits and repeat them. The names of all these commands start with `Map`.

There are three ways to use the commands, and each builds on the one before it:

- **In the console.** Type a command into the map editor's own console, and read its response below it.
- **In a change list.** Write many edits into a text file, and apply them all at once. If one of them fails, the map stays as it was. [Change Lists](/docs/modding/map-editor/api/change-lists) describes the file.
- **From a script or a program.** Send commands to the map editor through a local connection which is called the control plane. [Using The Control Plane](/docs/modding/map-editor/control-plane) explains how, with examples in PowerShell and C#, and [A Ring Of Trees](/docs/modding/map-editor/ring-of-trees) is a longer example, step by step.

An edit made by a command joins the same history as one made by hand, so Ctrl+Z undoes it, and it is saved in the same way.

Ramps and whole cliffs, lights, sounds, occluders, and the nodes of the bots are made with the tools of the map editor, on the same map. These edits join the same history, apart from lights and occluders, which Ctrl+Z does not undo.

## Opening The Map Editor

Press **Open Map Editor** in [WILLOWMAKER](/docs/utilities/willowmaker). WILLOWMAKER opens the map editor with its control plane on.

The map editor can also be opened without WILLOWMAKER, with the program in the `tools` directory of the game client:

```powershell
# On Windows, In The Context Of The Game Client's Directory
.\tools\map_editor.exe -controlplane
```

```bash
# On Linux, In The Context Of The Game Client's Directory
./tools/map_editor -controlplane
```

`-controlplane` lets scripts and programs connect. The console and change lists work without it.

## A First Edit

Open the console with Ctrl+F8, and type these lines one at a time. The first one closes the logo which covers the map when the map editor starts:

```
MapLogoClose
MapLoad caldavar
MapLookAt 8000 8000
MapEntityCreate Prop_Tree /world/props/trees/reborn_tree_2/model.mdf 8000 8000 ground 0 0 0 3
```

A tree now stands in the middle of Caldavar, and the response says exactly what was made. It is something along the lines of:

```
MapEdit: ok MapEntityCreate 1019 angles="0.0000 0.0000 0.0000" index="1019" model="/world/props/trees/reborn_tree_2/model.mdf" name="" position="8000.0000 8000.0000 0.0547" scale="3.0000" seed="0" skin="default" team="0" type="Prop_Tree" history="1"
```

The number after the command's name is the index of the new tree, and every command which changes the tree takes it. Use the index from your own response in place of `<index>`:

```
MapEntityMove <index> 8200 8000 ground
MapEntityScale <index> 5
UndoChange
```

`UndoChange` takes the last edit back, as Ctrl+Z does, and `RedoChange` makes it again.

`MapHelp` lists every command, and `MapHelp <command>` explains one of them.

## Keeping Your Maps

`MapSave` saves the map, and its response names the map and the file:

```
MapSave lava_lake
```

### While You Work On A Map

The map editor saves into `game/maps` in the game client's directory, and puts `map_` in front of the name, unless it starts with that already. The map above is saved as `map_lava_lake`, and `MapLoad map_lava_lake` opens it again. Saving from the File menu does the same.

The prefix keeps your maps apart from the ones which come with the game. If you open Caldavar and save it from the File menu, Caldavar stays as it is, and you get `map_caldavar` beside it, or `map_caldavar_2` if you have one already. Go on with that map the next time, and not with Caldavar.

### When The Map Is Finished

Move the file to `KONGOR/extensions/maps` in the game client's directory, and create the directory if it is not there yet. `KONGOR/extensions` is the place for everything which you add to the game, so a map which you get from somebody else goes there as well. The one file holds the whole map.

Take `map_` off the name when you move the file, so that `map_lava_lake.s2z` becomes `lava_lake.s2z`. Choose a name which no map of the game has, because your map would take its place.

To change a finished map, open it with `MapLoad lava_lake`. Saving it gives you a new `map_lava_lake` to work on, and the finished map stays as it is until you replace it.
