---
sidebar_position: 9
id: lights
title: Lights
description: Map Editor API Lights
slug: ./lights
---

# Lights

A light is a point which lights the ground, the foliage, the cliffs, and the models around it in a colour of its own, such as the glow of a fire or of a crystal. Lights change only what a map looks like: they do not remove the fog of war, and nobody sees further because of them. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

<div align="center">
    | Command          | Arguments                                                                          | Kind  | What It Does |
    |:-----------------|:-----------------------------------------------------------------------------------|:-----:|:----|
    | `MapLightCreate` | `<x> <y> <z> <red> <green> <blue> <falloff-start> <falloff-end> [<index>]`         | edit  | makes a new light |
    | `MapLightSet`    | `<index> <x> <y> <z> <red> <green> <blue> <falloff-start> <falloff-end>`           | edit  | gives a light new values, all of them at once |
    | `MapLightDelete` | `<index>`                                                                          | edit  | deletes a light |
    | `MapLightShow`   | `[<index>]`                                                                        | read  | prints all lights of the map, one line for each, or only the one with this index |
    | `MapExpectLight` | the same as `MapLightSet`                                                          | check | checks that the light with this index has these values |
    | `MapExpectLight` | `<index> absent`                                                                   | check | checks that the map has no light with this index |
</div>

These two lines put a red light and a white one above the ground of a new map, which `MapNew example 5 64` makes:

```
MapLightCreate 640 1024 150 1 0 0 0 400
MapLightCreate 1344 1024 150 1 1 1 0 800
```

The response has the index of the new light after the name of the command, and every command which changes the light takes it. This is the response to the first line:

```
MapEdit: ok MapLightCreate 0 index="0" position="640.0000 1024.0000 150.0000" color="1.0000 0.0000 0.0000" falloffstart="0.0000" falloffend="400.0000" history="1"
```

`MapLightShow` prints both lights, and `lights` in its last line says how many there are:

```
MapLightShow
MapEdit: light index="0" position="640.0000 1024.0000 150.0000" color="1.0000 0.0000 0.0000" falloffstart="0.0000" falloffend="400.0000"
MapEdit: light index="1" position="1344.0000 1024.0000 150.0000" color="1.0000 1.0000 1.0000" falloffstart="0.0000" falloffend="800.0000"
MapEdit: ok MapLightShow lights="2"
```

`MapLightSet` responds with all values from before it as `was` and after it as `now`, in the order of its arguments. On a map with a single red light in the middle, this line doubles the end of its falloff:

```
MapLightSet 0 1024 1024 150 1 0 0 0 800
MapEdit: ok MapLightSet 0 was="1024.0000 1024.0000 150.0000 1.0000 0.0000 0.0000 0.0000 400.0000" now="1024.0000 1024.0000 150.0000 1.0000 0.0000 0.0000 0.0000 800.0000" history="2"
```

`MapLightDelete` responds with the values of the deleted light, in the form of `MapLightCreate`.

## The Values Of A Light

<div align="center">
    | Value                  | What It Means |
    |:-----------------------|:----|
    | `x`, `y`, `z`          | where the light is, in game units; `ground` for `z` stands for the height of the ground at this place, and `keep`, which only `MapLightSet` takes, for the height which the light already has; `x` and `y` have to lie on the map |
    | `red`, `green`, `blue` | the colour of the light, as three numbers from 0 to 1 |
    | `falloff-start`        | the distance from the light up to which it has its full strength; 0 or more |
    | `falloff-end`          | the distance from the light at which it ends; more than `falloff-start` |
    | `index`                | the number of the light; without it, `MapLightCreate` takes the lowest number which is free; a number which another light has is refused |
</div>

All values have up to four decimals. A falloff which would change when the map is opened again is [refused](/docs/modding/map-editor/api/conventions#numbers).

Between the start and the end of its falloff, a light gets weaker evenly. On the ground, a light looks smaller than its end says, because its rim is dark. Both lights in this picture are white, have the same height, and start at 0. The left one ends at 300, and the right one at 600. The blue flags stand where the left light ends on the ground, and the orange flags where the right one does:

![Two white lights on dark ground, a small one between four blue flags and a large one between four orange flags](./009-lights.png)

## Good To Know

- **Give a light a height above the ground.** A light which lies on the ground lights very little of it. 150 above the ground is a good start.
- **At most four lights are visible at the same time.** If more than four of them reach the ground which is on the screen, the ground is lit by the four with the lowest indexes, and not by the nearest ones. A model is lit by the first four which reach it. Leave enough room between the lights, and give the most important ones the lowest indexes.
- **In a match,** only the lights near the middle of the screen are shown, so a light can be visible in the map editor and not in the game, and a light at exactly `0 0` is never shown.
- **Only some players see the lights.** They need "Dynamic Lights" and a "Shader Quality" of "High" in the graphics options, and a graphics card which can draw them, so the map should also be playable without them. If no light is visible in the map editor, `set vid_dynamicLights true` and `set vid_shaderLightingQuality 0` turn them on.
- **When a light is deleted,** the other lights keep their indexes. The next light which is made without an index gets the one which is free.
- **In a change list,** `MapLightCreate` needs the index as its last value, and a line before it has to check that this index is `absent`. Before `MapLightSet` and `MapLightDelete`, a line has to check the values of the light:

```
MapExpectLight 2 absent
MapLightCreate 1024 1500 150 0.2 0.5 1 0 500 2
MapExpectLight 0 640 1024 150 1 0 0 0 400
MapLightDelete 0
```
