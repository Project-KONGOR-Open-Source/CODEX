---
sidebar_position: 10
id: change-lists
title: Change Lists
description: Map Editor API Change Lists
slug: ./change-lists
---

# Change Lists

A change list is a text file with edit and check commands, one on each line. The map editor applies it as a whole or not at all, and the whole list is one step in the history.

<div align="center">
    | Command         | Arguments        | Kind    | What It Does |
    |:----------------|:-----------------|:-------:|:----|
    | `MapApplyEdits` | `<file> [check]` | control | applies a change list; with `check`, only tries it, and leaves the map as it was |
</div>

Put the file into the [user directory](/docs/modding/map-editor/control-plane#the-user-directory) of the map editor, which the command calls `~/`:

```
MapApplyEdits ~/my-changes.txt check
MapApplyEdits ~/my-changes.txt
```

## Writing One

```
// Make The Log Longer
MapExpectEntity 470 Prop_Scenery /world/props/d_cliff_deco3/model.mdf 8691.6143 6457.4595 -126.2410 -7.2000 6.4000 602.1999 6.2071
MapEntityScale 470 6.6000

// Show The Ground Of The Tile Beside It Again
MapExpectTile 284 54 1
MapTileCliff 284 54 0
```

- **Lines which start with `//`** are comments, and empty lines are ignored.
- **Only the double quote is special.** An argument with a space in it needs double quotes, and a double quote inside such an argument is written twice, as in `MapEntitySet 0 name "the ""old"" oak"`. The other [special characters](/docs/modding/map-editor/control-plane#special-characters) of the console have no meaning in a list.
- **Only edits and checks** can be in the list. It cannot load or save a map, or move the camera.
- **A check comes first.** Before the first edit of anything which is already on the map, a line has to check what is there. For textures, heights, colours, blockers, foliage, water, and areas, the check names the same rectangle as the edit. The check for an edit of a single tile or a single vertex names it as a rectangle too: x y x+1 y+1. Before a new entity or a new area, a line has to check that its index or its number is `absent`. Before `MapAreaTile` gives an area to a tile, a line has to check the values of this area with `MapExpectArea`, or make the area. This way, a list which was written for another version of the map stops, and does not change the wrong thing.
- **All numbers are written out.** `ground` and `keep` are not allowed, `MapEntityCreate` needs an index, and `MapAreaDefine` needs a number, so that the list does the same thing every time.

The responses of the read commands and of the edits hold the values in the form in which a list takes them, so a list can be put together from edits which you tried by hand.

### A List For A New Map

A list which builds a map from nothing starts with the line `// MapEdit: new`. It then needs no checks for the ground, because the ground of a new map is known. New entities, new areas, and the camera bounds still need theirs. Such a list only runs on a map which `MapNew` has just made.

## Running One

1. The map editor reads the whole list. If a line has a mistake, nothing is applied.
2. It applies the lines from top to bottom. If one fails, it undoes everything which the list has done.
3. It prints a response for each line, with the file and the number of the line, and one for the list at the end:

```
MapEdit: ~/ring-of-trees.txt:2: ok MapExpectEntity 6583 absent
MapEdit: ok MapApplyEdits ~/ring-of-trees.txt edits="8" checks="8" history="1"
```

The map is not saved. To get the same file every time, load the original map, apply the list once, and save the result under a new name.

## Watching One

Two settings let you follow a list while it is applied. Set them before you start the list:

<div align="center">
    | Setting          | What It Does |
    |:----------------:|:----|
    | `map_editPace`   | waits this many milliseconds between the lines; at `0`, the whole list is applied at once |
    | `map_editFollow` | `true` moves the camera to each edit |
</div>

```
set map_editPace 500
set map_editFollow true
```

[A Ring Of Trees](/docs/modding/map-editor/ring-of-trees) uses both.
