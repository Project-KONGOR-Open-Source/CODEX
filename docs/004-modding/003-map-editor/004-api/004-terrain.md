---
sidebar_position: 4
id: terrain
title: Terrain
description: Map Editor API Terrain
slug: ./terrain
---

# Terrain

The ground is a grid of square tiles. Each corner of a tile, called a vertex, has a height, and each tile has two layers of texture. [Places And Sizes](/docs/modding/map-editor/api/conventions#places-and-sizes) explains how tiles and vertices are numbered. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

## Reading

<div align="center">
    | Command         | Arguments                       | Kind | What It Does |
    |:----------------|:--------------------------------|:----:|:----|
    | `MapPointShow`  | `<x> <y>`                       | read | prints the height of the ground at a position, and the tile there |
    | `MapTileShow`   | `<tile-x> <tile-y>`             | read | prints a tile: whether its ground is hidden for a cliff, the heights of its corners, and its textures |
    | `MapHeightShow` | `<left> <top> <right> <bottom>` | read | prints the heights of a rectangle of vertices, one line for each row |
</div>

```
MapHeightShow 250 250 253 252
MapEdit: heights vertex="250 250" heights="0.0546875 0.0078125 0.0"
MapEdit: heights vertex="250 251" heights="0.0078125 0.0 0.0"
MapEdit: ok MapHeightShow 250 250 253 252
```

## Heights

<div align="center">
    | Command           | Arguments                                             | Kind | What It Does |
    |:------------------|:------------------------------------------------------|:----:|:----|
    | `MapHeight`       | `<vertex-x> <vertex-y> <height>`                      | edit | sets the height of one vertex |
    | `MapHeightFill`   | `<left> <top> <right> <bottom> <height>`              | edit | sets all vertices of a rectangle to one height |
    | `MapHeightRegion` | `<left> <top> <right> <bottom> <height> [<height> …]` | edit | sets each vertex of a rectangle to a height of its own, row by row, or all of them to one |
</div>

```
MapHeightRegion 250 250 252 252 1 2 3 4
MapEdit: ok MapHeightRegion 250 250 252 252 was="10.5 0.0078125 0.0078125 0.0" now="1.0 2.0 3.0 4.0" history="9"
```

- A height is a multiple of 1/256, because a map saves heights in such steps.
- A line in the console or in a request has room for the heights of a small rectangle only. For a larger one, put the line into a change list, which has no such limit.
- The vertices of a cliff tile cannot be changed while the setting `le_deformLockCliffVerts` is on, which it is unless you turn it off. The same holds for the tool which shapes the ground.
- Grass moves with the ground, but entities stay at the height which they have. Move them afterwards, with `ground` as their height.

## Cliffs And Textures

<div align="center">
    | Command          | Arguments                                                     | Kind | What It Does |
    |:-----------------|:--------------------------------------------------------------|:----:|:----|
    | `MapTileCliff`   | `<tile-x> <tile-y> <0\|1>`                                  | edit | 1 hides the ground of the tile, so that the model of a cliff can stand there, and 0 shows it again |
    | `MapTileTexture` | `<tile-x> <tile-y> <layer> <texture> <normal-map> <material>` | edit | sets the texture of one layer of a tile; the layer is 0 or 1 |
</div>

`MapList textures` prints every texture together with its normal map, and `MapList materials` prints the materials:

```
MapTileTexture 250 250 0 /world/terrain/textures/reborn_dirt_d.tga /world/terrain/textures/reborn_dirt_n.tga /world/terrain/materials/default.material
```

`MapTileCliff` changes only the ground. The cliff itself is an entity, which `MapEntityCreate` makes.

## Checking

<div align="center">
    | Command                | Arguments                                                     | Kind  | What It Checks |
    |:-----------------------|:--------------------------------------------------------------|:-----:|:----|
    | `MapExpectTile`        | `<tile-x> <tile-y> <0\|1>`                                  | check | whether the ground of the tile is hidden, as `MapTileCliff` sets it |
    | `MapExpectTileTexture` | `<tile-x> <tile-y> <layer> <texture> <normal-map> <material>` | check | the texture of one layer of a tile |
    | `MapExpectHeight`      | `<left> <top> <right> <bottom> <height> [<height> …]`         | check | the heights of a rectangle, given as `MapHeightRegion` takes them |
</div>
