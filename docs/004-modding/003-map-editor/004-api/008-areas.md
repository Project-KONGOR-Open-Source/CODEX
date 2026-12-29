---
sidebar_position: 8
id: areas
title: Areas
description: Map Editor API Areas
slug: ./areas
---

# Areas

An area is a name for a part of the ground, such as the river, a lane, or a jungle. The game uses these names: a ping in the river says "River" because the ground there belongs to the area `area_river`. An area does not stop units, and players do not see it. [Places And Sizes](/docs/modding/map-editor/api/conventions#places-and-sizes) explains how tiles are numbered. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

In the map editor, areas belong to the tool "Tile Defs". They can be seen while this tool is selected, with a click or with `MapToolSelect tiledef`.

## Making Two Areas

These four lines work on a new map, which `MapNew example 5 64` makes. The first two make a river and the top lane beside it, and the other two say which tiles belong to them:

```
MapAreaDefine area_river river,water 0 0 0 0.15 0.75
MapAreaDefine area_legion_top_lane lane,top 1 0 0.3 0.7 0.3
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
    | `MapExpectArea` | `<area> <name> <flags> <team> <lane> <red> <green> <blue>`    | check | checks that the area with this number has these values |
    | `MapExpectArea` | `<area> absent`                                               | check | checks that the map has no area with this number |
</div>

```
MapAreaDefine area_river river,water 0 0 0 0.15 0.75
MapEdit: ok MapAreaDefine area="0" name="area_river" flags="river, water" team="0" lane="0" colour="0.0000 0.1500 0.7500" history="1"
```

`MapAreaShow` prints the areas, and `areas` in its last line says how many there are:

```
MapAreaShow
MapEdit: area area="0" name="area_river" flags="river, water" team="0" lane="0" colour="0.0000 0.1500 0.7500"
MapEdit: area area="1" name="area_legion_top_lane" flags="lane, top" team="1" lane="0" colour="0.3000 0.7000 0.3000"
MapEdit: ok MapAreaShow areas="2"
```

<div align="center">
    | Value                  | What It Means |
    |:-----------------------|:----|
    | `name`                 | the name under which the game looks up the text for the area; if the game has no text under this name, it shows the name itself |
    | `flags`                | words which say what the area is for, with a comma between them, or `""` for none |
    | `team`                 | whose ground it is: 0 for nobody, 1 for the Legion, 2 for the Hellbourne |
    | `lane`                 | the number by which the game notices that a hero has changed lanes: 0 for the top lane, 1 for the middle lane, 2 for the bottom lane; an area which is no lane takes 0 as well, because the game reads the number only where the flags have `lane` |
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
    | `water`                                  | marks the ground for the few heroes whose abilities or looks change in water, such as Riptide |
    | `river`                                  | does nothing in the game; the maps of the game give it to their rivers |
</div>

- Heroes and items can use any other flag, so a mod can have flags of its own. A flag has lower case letters, digits, `_`, `-`, and `.` only, and an area cannot have the same flag twice.
- `outofbounds` works on maps which have the [setting](/docs/modding/map-editor/api/settings) `tiledbounds`. A new map does not have it, and `MapSetting tiledbounds true` turns it on.
- The order of the flags does not matter.
- A response writes the flags with a space after each comma. Give them without the space, or in double quotes.
- A response shows `NULL` for an area without flags, and the commands take `NULL` as well as `""`.

## The Tiles Of An Area

<div align="center">
    | Command             | Arguments                                                       | Kind  | What It Does |
    |:--------------------|:----------------------------------------------------------------|:-----:|:----|
    | `MapAreaTile`       | `<left> <top> <right> <bottom> <area\|none> [<area\|none> …]`   | edit  | sets the area of each tile of a rectangle, row by row, or the same area for all of them; `none` takes the area away |
    | `MapAreaShow`       | `<left> <top> <right> <bottom>`                                 | read  | prints the areas of a rectangle of tiles, one line for each row |
    | `MapExpectAreaTile` | the same as `MapAreaTile`                                       | check | checks the areas of a rectangle of tiles |
</div>

```
MapAreaTile 12 12 16 20 0
MapEdit: ok MapAreaTile 12 12 16 20 was="none" now="0" history="3"
```

`MapAreaShow` with a rectangle prints the number of each tile's area. In this row, the first four tiles belong to the river, and the other four to the lane:

```
MapAreaShow 12 13 20 14
MapEdit: areatiles tile="12 13" areas="0 0 0 0 1 1 1 1"
MapEdit: ok MapAreaShow 12 13 20 14
```

A tile belongs to one area or to none. When it gets another area, it leaves the old one.

A line with a value for each tile soon gets too long for the console. [Long Lines](/docs/modding/map-editor/api/conventions#long-lines) explains what to do then.

## Good To Know

- **To take back a new area,** use `UndoChange` while the map is still open. No command and no panel changes or deletes an area.
- **A name can be used once.** A second area with the same name is refused.
- **To see the areas in a screenshot,** enter `MapToolSelect tiledef`, and then use [`MapScreenshot`](/docs/modding/map-editor/api/camera-and-screenshots#screenshots-and-tools) with the word `tool`.
- **A team or a lane of 4294967295** in a response means that the map gives the area none. Older maps can have such areas. `MapExpectArea` takes the number, and `MapAreaDefine` does not.
- **In a change list,** `MapAreaDefine` needs the number of the area as its last value, and a line before it has to check that this number is `absent`. The number is always the next one which is free. It is the same as the number of areas, which the last line of `MapAreaShow` prints as `areas`:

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
