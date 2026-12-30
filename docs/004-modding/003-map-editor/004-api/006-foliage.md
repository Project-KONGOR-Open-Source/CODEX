---
sidebar_position: 6
id: foliage
title: Foliage
description: Map Editor API Foliage
slug: ./foliage
---

# Foliage

Foliage is the grass and the flowers which grow on the ground. Planting it takes two commands: the tiles decide which plants grow, and the vertices decide how many of them grow, and how large they are. [Places And Sizes](/docs/modding/map-editor/api/conventions#places-and-sizes) explains how tiles and vertices are numbered. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

A map has two layers of foliage, which grow side by side, so a tile can have two kinds of plants. The commands count the layers from 0, and the panel of the map editor counts them from 1.

## Planting Foliage

These two lines plant dandelions on a new map, which `MapNew example 5 64` makes. The first rectangle counts tiles, and the second one counts vertices:

```
MapFoliageTile 11 11 17 17 0 /world/foliage/textures/dandelions.tga 2
MapFoliageVertex 12 12 17 17 0 6 40 40 0 8 1
```

A tile already grows some plants when only one of its corners has any. The rectangle of the tiles therefore starts one tile further to the left and to the top than the rectangle of the vertices, and has the same right and bottom. At the edges of the map there is no such tile: both rectangles start at 0 at the left and the top edge, and the tiles end one lower than the vertices at the right and the bottom edge.

On a new map, every tile has a checkered texture instead of plants, and every vertex has a density and a scale of 0. The first line alone shows nothing, and the second line alone shows checkered squares.

## Which Plants

<div align="center">
    | Command                | Arguments                                                                              | Kind  | What It Does |
    |:-----------------------|:---------------------------------------------------------------------------------------|:-----:|:----|
    | `MapFoliageTile`       | `<left> <top> <right> <bottom> <layer> <texture> <quads> [<texture> <quads> …]`        | edit  | sets the plants of each tile of a rectangle, row by row, or the same plants for all of them |
    | `MapFoliageTileShow`   | `<left> <top> <right> <bottom> <layer>`                                                | read  | prints the plants of a rectangle of tiles, one line for each row |
    | `MapExpectFoliageTile` | the same as `MapFoliageTile`                                                           | check | checks the plants of a rectangle of tiles |
</div>

```
MapFoliageTile 20 11 22 12 1 /world/foliage/textures/greengrass.tga 2 /world/foliage/textures/briar.tga 3
MapEdit: ok MapFoliageTile 20 11 22 12 1 was="$checker 2" now="/world/foliage/textures/greengrass.tga 2 /world/foliage/textures/briar.tga 3" history="3"
```

`MapFoliageTileShow` prints the texture and the quads of each tile:

```
MapFoliageTileShow 20 11 22 12 1
MapEdit: foliagetiles tile="20 11" layer="1" foliage="/world/foliage/textures/greengrass.tga 2 /world/foliage/textures/briar.tga 3"
MapEdit: ok MapFoliageTileShow 20 11 22 12 1
```

- The texture is the picture of the plant, and [`MapList foliage`](/docs/modding/map-editor/api/maps#finding-names) prints the ones which the game has. Its name ends in `.tga`, even where the game has the file in another format.
- The quads are the flat pictures which cross each other in one tuft, from 1 to 255. The maps of the game use 2 almost everywhere.

## How Many, And How Large

<div align="center">
    | Command                  | Arguments                                                                                                                                | Kind  | What It Does |
    |:-------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------|:-----:|:----|
    | `MapFoliageVertex`       | `<left> <top> <right> <bottom> <layer> <density> <width> <height> <width-variance> <height-variance> <scale> [<density> …]`              | edit  | sets the six values of each vertex of a rectangle, row by row, or the same six for all of them |
    | `MapFoliageVertexShow`   | `<left> <top> <right> <bottom> <layer>`                                                                                                  | read  | prints the six values of each vertex of a rectangle, one line for each row |
    | `MapExpectFoliageVertex` | the same as `MapFoliageVertex`                                                                                                           | check | checks the six values of each vertex of a rectangle |
</div>

```
MapFoliageVertex 12 12 17 17 0 6 40 40 0 8 1
MapEdit: ok MapFoliageVertex 12 12 17 17 0 was="0.0 32.0 32.0 0.0 0.0 0.0" now="6.0 40.0 40.0 0.0 8.0 1.0" history="2"
```

`MapFoliageVertexShow` prints six numbers for each vertex. Here they are the values of the vertices `12 12` and `13 12`:

```
MapFoliageVertexShow 12 12 14 13 0
MapEdit: foliagevertices vertex="12 12" layer="0" foliage="6.0 40.0 40.0 0.0 8.0 1.0 6.0 40.0 40.0 0.0 8.0 1.0"
MapEdit: ok MapFoliageVertexShow 12 12 14 13 0
```

A line with six values for each vertex gets too long for the console after a few vertices. [Long Lines](/docs/modding/map-editor/api/conventions#long-lines) explains what to do then.

<div align="center">
    | Value                             | What It Means | Steps | Highest |
    |:----------------------------------|:----|:---:|:---:|
    | `density`                         | about how many tufts stand on a flat tile | 1/32 | 1023.96875 |
    | `width`, `height`                 | the size of a tuft in game units | 1/4 | 63.75 |
    | `width-variance`, `height-variance` | by how much the size of a tuft can differ from the width and the height | 1/4 | 63.75 |
    | `scale`                           | a factor for the width and the height | 1/4 | 63.75 |
</div>

A map saves the values in these steps, so a value between two steps is refused, and the response says which one is closest:

```
MapEdit: error MapFoliageVertex: <density>: "0.3" is not a multiple of 1/32, the steps the foliage can save; give 0.3125; nothing was changed
```

## Good To Know

- **A sensible density** is between 1 and 16, which is the highest one in the maps of the game. No more than 128 tufts stand on a tile.
- **Foliage is drawn only near the camera.** The setting `scene_foliageDrawDistance` decides how near, so look at new foliage from close by, and `gfx_foliage` has to be on.
- **Very small tufts are not drawn.** Each player's settings `vid_foliageMinHeight`, `vid_foliageMinWidth`, and `vid_foliageMinScale` decide what is too small: the height multiplied by the scale, the width multiplied by the scale, and the scale at the four corners of a tile.
- **There is a limit for dense foliage.** Each square of tiles which the game draws in one piece shows a limited number of quads of the same plant on the same layer, and leaves out the rest. A high density with several quads on every tile reaches this limit.
- **Nothing grows on steep ground.** The variable `vid_foliageMaxSlope` of the map decides how steep the ground can be, and [`MapVar`](/docs/modding/map-editor/api/settings) sets it. Tiles which are hidden for a cliff keep their foliage, so set the density there to 0.
- **A tile with 0 quads** grows nothing. A map can have one, although no map of the game does. `MapFoliageTileShow` prints the 0 and `MapExpectFoliageTile` takes it, but `MapFoliageTile` does not.
- **Foliage is only decoration.** It does not stop units, and it does not hide them. Players can reduce it or turn it off in their graphics options.
- **To compare two screenshots,** set `vid_foliageAnimateStrength` to 0 first, because the wind moves the foliage. This is a variable of the map, so set it back before you save, or the foliage does not move in a match either. Loading a map brings back the value which was saved with it. The tufts also stand in slightly different places on Windows and on Linux.
