---
sidebar_position: 13
id: change-lists
title: Change Lists
description: Map Editor API Change Lists
slug: ./change-lists
---

# Change Lists

A change list is a text file in UTF-8 with edit and check commands, one on each line. The map editor applies it as a whole or not at all, and the whole list is one step in the history.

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
- **The names of the commands** are written exactly as the tables have them, with their capital letters.
- **Only edits and checks** can be in the list. It cannot load or save a map, or move the camera.
- **A check comes first.** Before the first edit of anything which is already on the map, a line has to check what is there. [Checks](#checks) has the rules. This way, a list which was written for another version of the map stops, and does not change the wrong thing.
- **All numbers are written out.** `ground` and `keep` are not allowed, `MapEntityCreate`, `MapLightCreate`, and `MapSoundCreate` need an index, and `MapAreaDefine` needs a number, so that the list does the same thing every time.

The read commands print the values in the form in which a list takes them, row by row. An edit prints them in `was` and `now` in the same form, or once if all of them are the same, which a list takes as well. A list can therefore be put together from edits which you tried by hand.

If the values of a very large rectangle differ, `was` and `now` are a summary, such as `0.0 to 12.5` for heights. If the tiles had different textures before a `MapTileTextureFill`, its `was` names each of them only once, with commas between them. A list takes neither, so read such a rectangle with its read command first.

### Checks

<div align="center">
    | Before This Edit | The List Needs This Check |
    |:-----------------|:----|
    | `MapEntityMove`, `MapEntityRotate`, `MapEntityScale`, `MapEntitySet`, `MapEntityDelete` | `MapExpectEntity` with the index |
    | `MapTileCliff` | `MapExpectTile` with the tile |
    | `MapTileTexture`, `MapTileTextureFill` | `MapExpectTileTexture` with the rectangle and the layer |
    | `MapHeight`, `MapHeightFill`, `MapHeightRegion` | `MapExpectHeight` with the rectangle |
    | `MapVertexColour`, `MapBlocker`, `MapVisionBlocker`, `MapWaterTile`, `MapWaterVertex`, `MapAreaTile` | the check of the same name, such as `MapExpectBlocker`, with the rectangle |
    | `MapFoliageTile`, `MapFoliageVertex` | the check of the same name with the rectangle and the layer |
    | `MapLightSet`, `MapLightDelete` | `MapExpectLight` with the index |
    | `MapSoundSet`, `MapSoundDelete` | `MapExpectSound` with the index |
    | `MapSetting` | `MapExpectSetting` with the setting |
    | `MapVar` | `MapExpectVar` with the variable |
    | `MapCameraBounds` | `MapExpectCameraBounds`, or `MapExpectSetting camerabounds` |
    | `MapEntityCreate` | `MapExpectEntity <index> absent` |
    | `MapAreaDefine` | `MapExpectArea <area> absent` |
    | `MapLightCreate` | `MapExpectLight <index> absent` |
    | `MapSoundCreate` | `MapExpectSound <index> absent` |
</div>

- **The rectangle** of the check is the same one as that of the edit.
- **A single vertex or tile,** as in `MapHeight` and `MapTileTexture`, is a rectangle in the check, and its right and its bottom are one higher:

```
MapExpectHeight 5 5 6 6 0
MapHeight 5 5 3
```

- **An entity** is checked with `MapExpectEntity`, which compares its type, its model, its position, its angles, and its scale. `MapExpectEntityField` alone also counts as a check, but a value such as `team 0` is the same for many entities.
- **An area which `MapAreaTile` gives to a tile** needs a line of its own before it, which checks the values of this area with `MapExpectArea`, or makes the area with `MapAreaDefine`.
- **When two edits of a list overlap,** the check of the second one expects what the first one has left.

### A List For A New Map

A list which builds a map from nothing starts with the line `// MapEdit: new`. It then needs no checks for cliffs, textures, heights, colours, blockers, foliage, water, and the areas of tiles, because a new map has the same values everywhere. New entities, new areas, new lights, new sounds, and the settings and variables of the map still need theirs, and so does an area which `MapAreaTile` gives to a tile. Such a list only runs on a map which `MapNew` has just made.

## Running One

1. The map editor reads the whole list. If a line has a mistake, nothing is applied.
2. It applies the lines from top to bottom. If one fails, it undoes everything which the list has done.
3. It prints a response for each line, with the file and the number of the line, and one for the list at the end:

```
MapEdit: ~/ring-of-trees.txt:2: ok MapExpectEntity 6583 absent
MapEdit: ok MapApplyEdits ~/ring-of-trees.txt edits="8" checks="8" history="1"
```

The `history` of a line is the one from before the list, and the last line has the new one. While a list runs, every other edit, save, load, new map, and list is refused.

### When A List Fails

The response names the file and the line, and says what was wrong and what happened to the map. Here are three ways in which the list above can fail.

Without the check in front of `MapEntityScale`, the list breaks a rule, and no line is applied:

```
MapEdit: error MapApplyEdits ~/my-changes.txt: line 2: MapEntityScale 470: no earlier line checks the entity before this line edits it; nothing was changed
```

On a map where the tile has been changed already, the second check fails, and the edit before it is undone:

```
MapEdit: ~/my-changes.txt:2: ok MapExpectEntity 470
MapEdit: ~/my-changes.txt:3: ok MapEntityScale 470 was="6.2071" now="6.6000" history="1"
MapEdit: error ~/my-changes.txt:6: MapExpectTile 284 54: found cliff "0", expected "1"; the 1 edit of this run was undone
```

If the list is applied a second time, its first check fails:

```
MapEdit: error ~/my-changes.txt:2: MapExpectEntity 470: found scale "6.6000", expected "6.2071"; no edit had been made
```

### Saving The Result

The map is not saved. To get the same file every time, load the original map, apply the list once, and save the result under a new name.

## Watching One

Two settings let you follow a list while it is applied. Set them before you start the list:

<div align="center">
    | Setting          | What It Does |
    |:----------------:|:----|
    | `map_editPace`   | waits this many milliseconds between the lines; at `0`, the whole list is applied at once; with a number above the limit, the list is refused, and the response names the limit |
    | `map_editFollow` | `true` moves the camera to each edit |
</div>

```
set map_editPace 500
set map_editFollow true
```

`MapApplyEdits` with `check` uses neither setting.

[A Ring Of Trees](/docs/modding/map-editor/ring-of-trees) uses both.
