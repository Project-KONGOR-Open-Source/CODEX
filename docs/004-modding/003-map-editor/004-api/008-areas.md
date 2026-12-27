---
sidebar_position: 8
id: areas
title: Areas
description: Map Editor API Areas
slug: ./areas
---

# Areas

An area is a name for a part of the ground, such as the river, a lane, or a jungle. The game uses these names: a ping in the river says "River" because the ground there belongs to the area `area_river`. An area does not stop units, and players do not see it. [Places And Sizes](/docs/modding/map-editor/api/conventions#places-and-sizes) explains how tiles are numbered. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

In the map editor, areas belong to the tool "Tile Defs". They can be seen while this tool is selected.

## Making Two Areas

These four lines work on a new map, which `MapNew example 5 64` makes. The first two make a river and the top lane beside it, and the other two say which tiles belong to them:

```
MapAreaDefine area_river river,water 0 0 0 0.15 0.75
MapAreaDefine area_legion_top_lane lane,top 0 0 0.3 0.7 0.3
MapAreaTile 12 12 16 20 0
MapAreaTile 16 12 20 20 1
```

Each area has a number, and the tiles take that number. The first area of a map has the number 0, the next one has the number 1, and so on.

## The Areas Of A Map

<div align="center">
    | Command         | Arguments                                                     | Kind  | What It Does |
    |:----------------|:--------------------------------------------------------------|:-----:|:----|
    | `MapAreaDefine` | `<name> <flags> <team> <lane> <red> <green> <blue> [<area>]`  | edit  | makes a new area |
    | `MapAreaShow`   |                                                               | read  | prints the areas of the map, one line for each |
    | `MapExpectArea` | `<area> <name> <flags> <team> <lane> <red> <green> <blue>`    | check | that the area with this number has these values |
    | `MapExpectArea` | `<area> absent`                                               | check | that the map has no area with this number |
</div>

```
MapAreaDefine area_river river,water 0 0 0 0.15 0.75
MapEdit: ok MapAreaDefine area="0" name="area_river" flags="river, water" team="0" lane="0" colour="0.0000 0.1500 0.7500" history="1"
```

<div align="center">
    | Value                  | What It Means |
    |:-----------------------|:----|
    | `name`                 | the name of the text which the game shows for the area; if there is no such text, the game shows the name itself |
    | `flags`                | words which say what the area is for, with a comma between them, or `""` for none |
    | `team`                 | whose ground it is: 0 for nobody, 1 for the Legion, 2 for the Hellbourne |
    | `lane`                 | the number by which the game notices that a hero has changed lanes: 0 for the top lane, 1 for the middle lane, 2 for the bottom lane |
    | `red`, `green`, `blue` | the colour of the area in the map editor, as three numbers from 0 to 1 with up to four decimals |
    | `area`                 | the number of the area, which only a change list has to give |
</div>

### Flags

<div align="center">
    | Flags                                    | What They Do |
    |:----------------------------------------:|:----|
    | `lane` with `top`, `middle`, or `bottom` | choose the sound for a missing hero |
    | `spawn`                                  | together with a team, marks the ground where the heroes of this team can roll new abilities, in game modes which have this |
    | `outofbounds`                            | marks ground at which abilities and items cannot be aimed, apart from those which allow it |
</div>

- Heroes and items can use any other flag, so a mod can have flags of its own.
- `outofbounds` works on maps which have the setting `tiledbounds`. A new map does not have it, and the map editor has no way to turn it on.
- Flags are in lower case, and their order does not matter.
- A response shows `NULL` for an area without flags, and the commands take `NULL` as well as `""`.

## The Tiles Of An Area

<div align="center">
    | Command             | Arguments                                                       | Kind  | What It Does |
    |:--------------------|:----------------------------------------------------------------|:-----:|:----|
    | `MapAreaTile`       | `<left> <top> <right> <bottom> <area\|none> [<area\|none> …]`   | edit  | sets the area of each tile of a rectangle, row by row, or the same area for all of them; `none` takes the area away |
    | `MapAreaShow`       | `<left> <top> <right> <bottom>`                                 | read  | prints the areas of a rectangle of tiles, one line for each row |
    | `MapExpectAreaTile` | the same as `MapAreaTile`                                       | check | compares the areas of a rectangle of tiles |
</div>

```
MapAreaTile 12 12 16 20 0
MapEdit: ok MapAreaTile 12 12 16 20 was="none" now="0" history="3"
```

A tile belongs to one area or to none. When it gets another area, it leaves the old one.

## Good To Know

- **To take back a new area,** use `UndoChange` while the map is still open. No command and no panel changes or deletes an area.
- **A name can be used once.** A second area with the same name is refused.
- **To see the areas in a screenshot,** select the tool "Tile Defs" and use `MapScreenshot` with the word `tool`.
- **In a change list,** `MapAreaDefine` needs the number of the area as its last value, and a line before it has to check that this number is `absent`. The number is always the next one which is free, and `MapAreaShow` prints how many areas there are:

```
MapExpectArea 0 absent
MapAreaDefine area_river river,water 0 0 0 0.15 0.75 0
MapExpectAreaTile 12 12 16 20 none
MapAreaTile 12 12 16 20 0
```

- **To give tiles an area which the map already has,** a change list first has to check the values of this area, because its number can belong to another area on another map. `MapAreaShow` prints the values:

```
MapExpectArea 0 area_river river,water 0 0 0 0.15 0.75
MapExpectAreaTile 20 12 24 20 none
MapAreaTile 20 12 24 20 0
```
