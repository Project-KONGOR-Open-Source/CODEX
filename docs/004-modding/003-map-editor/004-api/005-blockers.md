---
sidebar_position: 5
id: blockers
title: Blockers
description: Map Editor API Blockers
slug: ./blockers
---

# Blockers

Blockers decide where units can walk and how far players can see. Movement blockers belong to the vertices of the ground, and vision blockers belong to its tiles. [Places And Sizes](/docs/modding/map-editor/api/conventions#places-and-sizes) explains how tiles and vertices are numbered. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

## Movement

<div align="center">
    | Command            | Arguments                                         | Kind  | What It Does |
    |:-------------------|:--------------------------------------------------|:-----:|:----|
    | `MapBlocker`       | `<left> <top> <right> <bottom> <0\|1> [<0\|1> …]` | edit  | sets each vertex of a rectangle to a value of its own, row by row, or all of them to one; 1 is a blocker, and 0 is none |
    | `MapBlockerShow`   | `<left> <top> <right> <bottom>`                   | read  | prints the movement blockers of a rectangle of vertices, one line for each row |
    | `MapExpectBlocker` | the same as `MapBlocker`                          | check | checks the movement blockers of a rectangle of vertices |
</div>

```
MapBlocker 4 4 8 7 1 1 1 0 1 1 0 1 0 1 1 1
MapEdit: ok MapBlocker 4 4 8 7 was="0" now="1 1 1 0 1 1 0 1 0 1 1 1" history="1"
```

`MapBlockerShow` prints the same values, one line for each row:

```
MapBlockerShow 4 4 8 7
MapEdit: blockers vertex="4 4" blockers="1 1 1 0"
MapEdit: blockers vertex="4 5" blockers="1 1 0 1"
MapEdit: blockers vertex="4 6" blockers="0 1 1 1"
MapEdit: ok MapBlockerShow 4 4 8 7
```

A line with a value for each vertex or tile soon gets too long for the console. [Long Lines](/docs/modding/map-editor/api/conventions#long-lines) explains what to do then.

A tile stops units only when all four of its corners are blockers, so a single vertex stops nobody. To close a block of tiles, give a rectangle whose right and bottom are one higher than those of the tiles.

## Vision

<div align="center">
    | Command                  | Arguments                                         | Kind  | What It Does |
    |:-------------------------|:--------------------------------------------------|:-----:|:----|
    | `MapVisionBlocker`       | `<left> <top> <right> <bottom> <0\|1> [<0\|1> …]` | edit  | sets each tile of a rectangle to a value of its own, row by row, or all of them to one; 1 is a blocker, and 0 is none |
    | `MapVisionBlockerShow`   | `<left> <top> <right> <bottom>`                   | read  | prints the vision blockers of a rectangle of tiles, one line for each row |
    | `MapExpectVisionBlocker` | the same as `MapVisionBlocker`                    | check | checks the vision blockers of a rectangle of tiles |
</div>

```
MapVisionBlockerShow 4 4 8 7
MapEdit: visionblockers tile="4 4" blockers="1 1 1 0"
MapEdit: visionblockers tile="4 5" blockers="1 1 0 1"
MapEdit: visionblockers tile="4 6" blockers="0 1 1 1"
MapEdit: ok MapVisionBlockerShow 4 4 8 7
```

The game measures sight in squares of several tiles, and one vision blocker blocks the whole square which it lies in. In a match, the blocked area can therefore reach further than the tiles which you set.

## Example

These two lines close the six tiles of the rectangle `12 12 15 14` to units and to sight. The first rectangle counts vertices, and the second one counts tiles:

```
MapBlocker 12 12 16 15 1
MapVisionBlocker 12 12 15 14 1
```

## Good To Know

- **Place the cliffs first, and set the blockers afterwards.** Whenever the cliff tool places or removes a cliff, it calculates the movement blockers in a wide area around it again, and those which you set there are lost. An undo brings them back. `MapTileCliff` and `MapEntityCreate` leave the blockers as they are.
- **Select the blocker tool to see the blockers,** with a click or with `MapToolSelect blocker`. Those for movement are red and those for vision are yellow, and one kind is shown at a time. The panel of the tool chooses which one, and so does the setting `le_blockerMode`: `set le_blockerMode 0` shows those for movement, and `set le_blockerMode 1` those for vision. [`MapScreenshot`](/docs/modding/map-editor/api/camera-and-screenshots#screenshots-and-tools) with `tool` takes a picture of them. A tile with three blocked corners is drawn half red, although it does not stop units.
- **Other numbers than 0 and 1** can be in an older map, and one map of the game has some. The read commands print them, the checks take every number from 0 to 255, and they stay in the map until you change them.
