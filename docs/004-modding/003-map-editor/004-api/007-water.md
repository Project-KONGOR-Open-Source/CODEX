---
sidebar_position: 7
id: water
title: Water
description: Map Editor API Water
slug: ./water
---

# Water

Water is a second surface above the ground, with a height of its own. Making it takes two commands: the tiles decide how the water looks and sounds, and the vertices decide how high it is, how clear it is, and where it flows. [Places And Sizes](/docs/modding/map-editor/api/conventions#places-and-sizes) explains how tiles and vertices are numbered. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

## Making A Pond

These three lines make a pond on a new map, which `MapNew example 5 64` makes. The first one lowers the ground, and the other two fill the hole with water:

```
MapHeightFill 12 12 17 17 -60
MapWaterTile 11 11 17 17 /world/water/materials/river.material river
MapWaterVertex 12 12 17 17 -10 255 127 127
```

Water can be seen where it is higher than the ground. Change the ground first and add the water afterwards, because the water stays at its height when the ground changes.

The water fades out over the tiles around its vertices, and those tiles need the material too. The rectangle of the tiles therefore starts one tile further to the left and to the top than the rectangle of the vertices, and has the same right and bottom. At the edges of the map there is no such tile: both rectangles start at 0 at the left and the top edge, and the tiles end one lower than the vertices at the right and the bottom edge.

## Look And Sound

<div align="center">
    | Command              | Arguments                                                                                  | Kind  | What It Does |
    |:---------------------|:-------------------------------------------------------------------------------------------|:-----:|:----|
    | `MapWaterTile`       | `<left> <top> <right> <bottom> <material> <effect\|none> [<material> <effect\|none> …]`    | edit  | sets the material and the effect of each tile of a rectangle, row by row, or the same for all of them |
    | `MapWaterTileShow`   | `<left> <top> <right> <bottom>`                                                            | read  | prints the materials and the effects of a rectangle of tiles, one line for each row |
    | `MapExpectWaterTile` | the same as `MapWaterTile`                                                                 | check | checks the materials and the effects of a rectangle of tiles |
</div>

```
MapWaterTile 11 11 17 17 /world/water/materials/river.material river
MapEdit: ok MapWaterTile 11 11 17 17 was="/world/water/materials/default.material none" now="/world/water/materials/river.material river" history="2"
```

`MapWaterTileShow` prints the material and the effect of each tile:

```
MapWaterTileShow 11 11 13 12
MapEdit: watertiles tile="11 11" water="/world/water/materials/river.material river /world/water/materials/river.material river"
MapEdit: ok MapWaterTileShow 11 11 13 12
```

- The material is how the water looks, and [`MapList materials /world/water`](/docs/modding/map-editor/api/maps#finding-names) prints the ones which the game has.
- The effect decides which sound and which splash a footstep in the water makes. The maps of the game use `river`, `well`, `tar`, and `tarpit`, and `none` stands for no effect. Another name is saved as well, but a footstep there has no sound and no splash, so check the spelling. These names are not in the list which `MapList effects` prints.
- A footstep only has the effect of the water where all four corners of the tile have an opacity above 128, and where the water is not lower than the ground.

## Height, Opacity, And Flow

<div align="center">
    | Command                | Arguments                                                                              | Kind  | What It Does |
    |:-----------------------|:---------------------------------------------------------------------------------------|:-----:|:----|
    | `MapWaterVertex`       | `<left> <top> <right> <bottom> <height> <opacity> <flow-x> <flow-y> [<height> …]`      | edit  | sets the four values of each vertex of a rectangle, row by row, or the same four for all of them |
    | `MapWaterVertexShow`   | `<left> <top> <right> <bottom>`                                                        | read  | prints the four values of each vertex of a rectangle, one line for each row |
    | `MapExpectWaterVertex` | the same as `MapWaterVertex`                                                           | check | checks the four values of each vertex of a rectangle |
</div>

```
MapWaterVertex 12 12 17 17 -10 255 127 127
MapEdit: ok MapWaterVertex 12 12 17 17 was="0.0 0 127 127" now="-10.0 255 127 127" history="3"
```

`MapWaterVertexShow` prints four numbers for each vertex. Here they are the values of the vertices `12 12` and `13 12`:

```
MapWaterVertexShow 12 12 14 13
MapEdit: watervertices vertex="12 12" water="-10.0 255 127 127 -10.0 255 127 127"
MapEdit: ok MapWaterVertexShow 12 12 14 13
```

A line with a value for each vertex or tile soon gets too long for the console. [Long Lines](/docs/modding/map-editor/api/conventions#long-lines) explains what to do then.

<div align="center">
    | Value              | What It Means | Which Numbers |
    |:-------------------|:----|:----|
    | `height`           | the height of the water in game units, measured in the same way as the height of the ground | multiples of 1/256 |
    | `opacity`          | how strong the colour of the water and its reflections are; 0 is no water | whole numbers from 0 to 255 |
    | `flow-x`, `flow-y` | in which direction the picture of the water moves, and how fast; a number below 127 moves it towards the higher x or y, 127 is still, and a number above 127 moves it towards the lower x or y; 0 and 255 are the fastest | whole numbers from 0 to 255 |
</div>

On a new map, every vertex has an opacity of 0, so there is no water anywhere.

## Good To Know

- **Water does not stop units, and it does not slow them down.** To close a lake to units, set [blockers](/docs/modding/map-editor/api/blockers).
- **For water with a slope,** use an opacity of 250 or more. With a lower one, large areas are drawn flat between their corners.
- **The flow** only changes the picture. Not every material shows it: `/world/water/materials/caldavar.material` does, and the material of the pond above does not. Players only see the flow with the better settings for water. Small ripples move everywhere, also where the flow is still.
- **At the right and the bottom edge of the map,** the last vertices save all four values, but only their height can be seen.
- **Two screenshots of water are never the same,** because all water in the game moves. To compare the water of two maps, use the check commands.
- **An effect such as `#0`** in a response is a number without a name. Older maps have such tiles, and they have no effect. `MapExpectWaterTile` takes the number, and `MapWaterTile` does not.
