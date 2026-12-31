---
sidebar_position: 1
id: conventions
title: Conventions
description: Map Editor API Conventions
slug: ./conventions
---

# Conventions

This page explains what holds for all commands of the map editor, and what the words in the tables of the other pages mean.

## The Commands

<div align="center">
    | Page                                                                          | What Its Commands Do |
    |:-----------------------------------------------------------------------------:|:----|
    | [Maps](/docs/modding/map-editor/api/maps)                                     | open, make, and save maps, and list what a map can be given |
    | [Entities](/docs/modding/map-editor/api/entities)                             | read and change what stands on the map, such as trees, buildings, and creatures |
    | [Terrain](/docs/modding/map-editor/api/terrain)                               | read and change the ground: its heights, its textures, its colours, and where cliffs stand |
    | [Blockers](/docs/modding/map-editor/api/blockers)                             | read and change where units can walk, and what blocks sight |
    | [Foliage](/docs/modding/map-editor/api/foliage)                               | read and change the grass and the flowers on the ground |
    | [Water](/docs/modding/map-editor/api/water)                                   | read and change rivers and lakes |
    | [Areas](/docs/modding/map-editor/api/areas)                                   | give names to parts of the ground, such as the river and the lanes |
    | [Lights](/docs/modding/map-editor/api/lights)                                 | place lights above the ground, and set their colour and how far they reach |
    | [Sounds](/docs/modding/map-editor/api/sounds)                                 | place sounds on the map, such as water and birds, and set how loud they are and how far they are heard |
    | [Settings](/docs/modding/map-editor/api/settings)                             | set the name, the teams, the music, and the bounds of the map, and its light, its sky, and its clouds |
    | [Camera And Screenshots](/docs/modding/map-editor/api/camera-and-screenshots) | move the camera, select a tool, take pictures, and limit how far players can look |
    | [Change Lists](/docs/modding/map-editor/api/change-lists)                     | apply many edits as one |
    | [Files Of A Map](/docs/modding/map-editor/api/files-of-a-map)                 | give the map files of its own, such as textures, sounds, and a picture for the minimap |
</div>

The map editor explains its own commands too, always for the version which you have:

<div align="center">
    | Command   | Arguments     | Kind    | What It Does |
    |:----------|:--------------|:-------:|:----|
    | `MapHelp` | `[<command>]` | control | prints every command with its arguments and its meaning, or only the one which is named |
</div>

In the column "Arguments", `<…>` stands for a value which you give, and an argument in square brackets can be left out. A `|` stands between two choices, as in `<0|1>`, and `…` means that the values before it can be given again; `MapHelp` writes it as three full stops. The words `none`, `absent`, `check`, `ground`, `keep`, `true`, and `false` are typed as they are, in lower case, and so is the `tool` of `MapScreenshot`. `NULL`, which stands for a value which is not there, is typed in capitals.

The column "Kind" says what a command does to the map, and whether a [change list](/docs/modding/map-editor/api/change-lists) can hold it:

<div align="center">
    | Kind    | What It Does                                                     | In A Change List |
    |:-------:|:-----------------------------------------------------------------|:---:|
    | read    | prints something, and changes nothing                            | no |
    | edit    | changes the map, as one step in the history                      | yes |
    | check   | compares the map with the values given, and fails if they differ | yes |
    | control | does something else, such as saving the map or moving the camera | no |
</div>

## Responses

Each command prints one line which says how it went, and which starts with `MapEdit: ok` or `MapEdit: error`:

```
MapEdit: ok MapEntityRotate 6099 was="0.0000 0.0000 204.8000" now="0.0000 0.0000 90.0000" history="3"
MapEdit: error MapEntityMove 999999: no entity has index 999999; nothing was changed
```

- **An edit** responds with the values from before it as `was`, with the values after it as `now`, and with the number of steps in the history as `history`. For a rectangle, `was` and `now` hold the values row by row, or only once if all of them are the same. For a very large rectangle they are a summary, which [Change Lists](/docs/modding/map-editor/api/change-lists#writing-one) explains.
- **An edit which makes something new** responds with the values of the new thing instead of `was` and `now`.
- **An error** explains what was wrong. Unless it says otherwise, nothing was changed.
- **An edit or a change list which comes while somebody paints or drags with a tool** is refused, and the response says that the tool is in the middle of an action. Send it again when the stroke or the drag has ended. A drag with the tools for occluders and for the nodes of the bots stops neither.
- **A command which prints more,** such as `MapInfo`, prints it in lines of its own before that line. They start with `MapEdit:` as well.
- **`NULL`** stands for a value which is not there.

## Places And Sizes

- **Positions** are in game units. The x and y axes lie on the ground, and z is the height.
- **Tiles** are the squares which the ground is made of, numbered from 0. `MapInfo` prints how long the side of a tile is as `scale`. With a scale of 32, tile 250 starts at 8000.
- **Vertices** are the corners of the tiles, and the ground has a height at each of them. Vertex 250 is the corner where tile 250 starts. A map has one more vertex than tiles in each direction.
- **Rectangles** of vertices or tiles are given as left, top, right, and bottom, and the right and the bottom are not part of the rectangle. The rectangle `250 250 253 252` has three vertices in each of two rows, and the rectangle `250 250 251 251` is a single one. The left is the lower x, and the top is the lower y.
- **Row by row** is the order of the values in a rectangle. A command which takes a value for each vertex or tile takes the top row first, and each row from left to right. The read commands print the values in the same order, one row on each line.
- **Angles** are in degrees, in the order pitch, roll, and yaw. Yaw turns an entity on the spot.
- **Scales** are factors, where 1 is the size of the model.

On the screen, x grows to the right and y grows upwards while the camera has a yaw of 0, as it has after `MapLookAt 8000 8000`. The top row of a rectangle is then the lowest one on the screen.

### Long Lines

A line in the console or in a request has room for a limited number of words and characters. A command which takes a value for each vertex or tile reaches this limit with a small rectangle, and sooner if each vertex or tile takes several values. The console then prints the line with `too many arguments!` after it or `Command too long:` before it, and no line which starts with `MapEdit:`. The command does not run, and a request has the status `failed`.

Put such a line into a [change list](/docs/modding/map-editor/api/change-lists), which has no such limit.

## Numbers

The map editor saves exactly what you give it, so it refuses a number which it could not save, and says which one is closest:

```
MapEdit: error MapEntityMove: <x>: "8983.6311" is held as 8983.6309; give that value; nothing was changed
MapEdit: error MapHeight: <height>: "10.001" is not a multiple of 1/256, the steps of the ground's heights; give 10.0; nothing was changed
```

Some large numbers with decimals can be saved, but come back a little different when the map is opened again. A light or a sound with such a falloff is refused as well, and so is such a number in a setting of the map:

```
MapEdit: error MapLightSet 0: a load of the saved map would read 1024.2723 as 1024.2721; a close number which it gives back is 1024.2731; nothing was changed
```

Whole numbers are the easiest. A number from a response can be given back to a check, and to an edit as well, apart from the few values which a map can hold and no edit sets. The pages name them. Write decimals with a point, and write no exponent and no plus sign.

## Names And Files

- **An index** is the number of an entity, a light, or a sound. Each of the three kinds is numbered separately, so a map can have an entity 0, a light 0, and a sound 0. An index stays the same as long as the entity, the light, or the sound exists.
- **Files of the game** are named by their paths, such as `/world/props/trees/t_1/model.mdf`. [`MapList`](/docs/modding/map-editor/api/maps#finding-names) finds them.
- **Names of maps** have lower case letters, digits, and `_` only.
- **An argument with a space in it** goes into double quotes.
