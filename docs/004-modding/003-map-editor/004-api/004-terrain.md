---
sidebar_position: 4
id: terrain
title: Terrain
description: Map Editor API Terrain
slug: ./terrain
---

# Terrain

The ground is a grid of square tiles. Each corner of a tile, called a vertex, has a height and a colour, and each tile has two layers of texture. [Places And Sizes](/docs/modding/map-editor/api/conventions#places-and-sizes) explains how tiles and vertices are numbered. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

## Reading

<div align="center">
    | Command               | Arguments                               | Kind | What It Does |
    |:----------------------|:----------------------------------------|:----:|:----|
    | `MapPointShow`        | `<x> <y>`                               | read | prints the height of the ground at a position, and the tile there |
    | `MapTileShow`         | `<tile-x> <tile-y>`                     | read | prints a tile: whether its ground is hidden for a cliff, the heights of its corners, and its textures |
    | `MapTileTextureShow`  | `<left> <top> <right> <bottom> <layer>` | read | prints the textures of one layer of a rectangle of tiles, one line for each row |
    | `MapHeightShow`       | `<left> <top> <right> <bottom>`         | read | prints the heights of a rectangle of vertices, one line for each row |
    | `MapVertexColourShow` | `<left> <top> <right> <bottom>`         | read | prints the colours of a rectangle of vertices, one line for each row |
</div>

```
MapHeightShow 250 250 253 252
MapEdit: heights vertex="250 250" heights="0.0546875 0.0078125 0.0"
MapEdit: heights vertex="250 251" heights="0.0078125 0.0 0.0"
MapEdit: ok MapHeightShow 250 250 253 252
```

Each line names the first tile or vertex of its row. The values follow from left to right.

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

- A height is a multiple of 1/256, because a map saves heights in such steps. A height outside the range of the map is refused, and the response names the range.
- A line with a height for each vertex soon gets too long for the console. [Long Lines](/docs/modding/map-editor/api/conventions#long-lines) explains what to do then. The same holds for the colours and the textures below.
- The vertices of a cliff tile cannot be changed while the setting `le_deformLockCliffVerts` is on, which it is unless you turn it off. The same holds for the tool which shapes the ground. If one vertex of a rectangle is such a vertex, the whole command is refused, and the response names the vertex. Leave it out with smaller rectangles, or enter `set le_deformLockCliffVerts false` in the console first.
- [Foliage](/docs/modding/map-editor/api/foliage) moves with the ground, but entities and [water](/docs/modding/map-editor/api/water) stay at the height which they have. Move entities afterwards, with `ground` as their height.

## Cliffs And Textures

<div align="center">
    | Command              | Arguments                                                                 | Kind | What It Does |
    |:---------------------|:--------------------------------------------------------------------------|:----:|:----|
    | `MapTileCliff`       | `<tile-x> <tile-y> <0\|1>`                                                | edit | 1 hides the ground of the tile, so that the model of a cliff can stand there, and 0 shows it again |
    | `MapTileTexture`     | `<tile-x> <tile-y> <layer> <texture> <normal-map> <material>`             | edit | sets the texture of one layer of a tile; the layer is 0 or 1 |
    | `MapTileTextureFill` | `<left> <top> <right> <bottom> <layer> <texture> <normal-map> <material>` | edit | sets the texture of one layer of all tiles of a rectangle |
</div>

`MapList textures` prints every texture together with its normal map, and `MapList materials` prints the materials:

```
MapTileTexture 250 250 0 /world/terrain/textures/reborn_dirt_d.tga /world/terrain/textures/reborn_dirt_n.tga /world/terrain/materials/default.material
```

`MapTileCliff` changes only the ground. The cliff itself is an entity, which `MapEntityCreate` makes.

The map editor's own textures, such as `$checker` and `$flat_dull`, can be used too. In the console the `$` is written as `\$`, and in a change list as it is. The names of all other textures and normal maps end in `.tga`, even where the game has the file in another format.

## Colours

<div align="center">
    | Command           | Arguments                                                                                     | Kind | What It Does |
    |:------------------|:----------------------------------------------------------------------------------------------|:----:|:----|
    | `MapVertexColour` | `<left> <top> <right> <bottom> <red> <green> <blue> <alpha> [<red> <green> <blue> <alpha> …]` | edit | sets each vertex of a rectangle to a colour of its own, row by row, or all of them to one |
</div>

```
MapVertexColour 12 5 13 6 10 20 30 40
MapEdit: ok MapVertexColour 12 5 13 6 was="255 255 255 0" now="10 20 30 40" history="2"
```

`MapVertexColourShow` prints four numbers for each vertex. Here they are the colours of the vertices `12 5` and `13 5`:

```
MapVertexColourShow 12 5 14 6
MapEdit: colours vertex="12 5" colours="10 20 30 40 255 255 255 0"
MapEdit: ok MapVertexColourShow 12 5 14 6
```

- **Red, green, and blue** go from 0 to 255 and tint the ground and the cliffs which stand on it. `255 255 255` leaves the textures as they are, and `0 0 0` makes the ground black.
- **Alpha** goes from 0 to 255 as well. It is not a transparency, but says how much of texture layer 1 is visible: with 0 a tile shows only layer 0, with 255 only layer 1, and between them a mix of both.
- **Colours blend between vertices.** A vertex belongs to four tiles, so its colour and its alpha fade out over all four.

### A Second Texture

To blend another texture into the ground, first put it on layer 1 of every tile which the alpha will touch, and then raise the alpha of the vertices:

```
MapTileTextureFill 11 11 17 17 1 /world/terrain/textures/reborn_dirt_d.tga /world/terrain/textures/reborn_dirt_n.tga /world/terrain/materials/default.material
MapVertexColour 12 12 17 17 255 255 255 255
```

The first rectangle counts tiles, and the second one counts vertices. The tiles around the edge are included, because the alpha fades out over them. On a new map, layer 1 of all tiles is a black and white checker, which shows on a tile that was left out.

`MapTileTextureShow` prints the three files of each tile. Here is the corner of the rectangle, where the tile `16 16` has the new texture, and the three tiles around it still have the checker:

```
MapTileTextureShow 16 16 18 18 1
MapEdit: tiletextures tile="16 16" layer="1" textures="/world/terrain/textures/reborn_dirt_d.tga /world/terrain/textures/reborn_dirt_n.tga /world/terrain/materials/default.material $checker $flat_dull /world/terrain/materials/default.material"
MapEdit: tiletextures tile="16 17" layer="1" textures="$checker $flat_dull /world/terrain/materials/default.material $checker $flat_dull /world/terrain/materials/default.material"
MapEdit: ok MapTileTextureShow 16 16 18 18 1
```

## Checking

<div align="center">
    | Command                 | Arguments                                                                                                       | Kind  | What It Does |
    |:------------------------|:----------------------------------------------------------------------------------------------------------------|:-----:|:----|
    | `MapExpectTile`         | `<tile-x> <tile-y> <0\|1>`                                                                                      | check | checks whether the ground of the tile is hidden, as `MapTileCliff` sets it |
    | `MapExpectTileTexture`  | `<left> <top> <right> <bottom> <layer> <texture> <normal-map> <material> [<texture> <normal-map> <material> …]` | check | checks the texture of one layer of a rectangle of tiles, given once for each of them, row by row, or once for all |
    | `MapExpectHeight`       | `<left> <top> <right> <bottom> <height> [<height> …]`                                                           | check | checks the heights of a rectangle of vertices, given as `MapHeightRegion` takes them |
    | `MapExpectVertexColour` | the same as `MapVertexColour`                                                                                   | check | checks the colours of a rectangle of vertices |
</div>
