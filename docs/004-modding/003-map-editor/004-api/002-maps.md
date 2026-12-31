---
sidebar_position: 2
id: maps
title: Maps
description: Map Editor API Maps
slug: ./maps
---

# Maps

The map editor has one map open at a time, and every command works on that one. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

## Opening And Saving

<div align="center">
    | Command   | Arguments                                                   | Kind    | What It Does |
    |:----------|:------------------------------------------------------------|:-------:|:----|
    | `MapInfo` |                                                             | read    | prints the name of the map, how many tiles it has, its scale, the size of its cliffs, how many entities it has, its highest index, its bounds, and where the history stands |
    | `MapLoad` | `<name>`                                                    | control | opens a map |
    | `MapSave` | `<name>`                                                    | control | saves the map under the name, with `map_` in front of it, and prints the name and the file |
    | `MapNew`  | `<name> <size> <scale> [<texel-density> [<texture-scale>]]` | control | makes a new, empty map |
</div>

:::warning
    `MapLoad` and `MapNew` do not ask whether to save the open map first. Edits which were not saved are lost, and so is the history.
:::

- **`MapSave`** always needs a name, so that nothing is overwritten by accident. A map of yours which already has the name is replaced. [Keeping Your Maps](/docs/modding/map-editor/overview#keeping-your-maps) explains where the file goes, and why the name gets `map_`.
- **The size** of a new map counts doublings: 5 makes a map of 32 by 32 tiles, 6 makes one of 64 by 64, and so on.
- **The scale** of a new map is the length of a tile's side in game units.

```
MapNew lava_lake 5 64
MapEdit: ok MapNew lava_lake tiles="32 32" scale="64.0000"
```

`MapInfo` prints both for the open map:

```
MapInfo
MapEdit: info name="lava_lake" tiles="32 32" scale="64.0000" cliffsize="4" entities="0" highestindex="NULL" camerabounds="0.0000 0.0000 2048.0000 2048.0000" gamebounds="0.0000 0.0000 2048.0000 2048.0000" history="0 0"
MapEdit: ok MapInfo
```

- **`cliffsize`** is how many tiles a piece of a cliff is long and wide.
- **`highestindex`** is the highest index of an entity, and `NULL` on a map without entities.
- **`camerabounds`** is the part of the map in which players can move their view, and [`MapCameraBounds`](/docs/modding/map-editor/api/camera-and-screenshots#the-bounds-of-the-players-view) sets it. `gamebounds` is the part which units cannot leave, and [`MapSetting`](/docs/modding/map-editor/api/settings) sets it.

## Undoing

<div align="center">
    | Command      | What It Does |
    |:-------------|:----|
    | `UndoChange` | takes the last step of the history back, as Ctrl+Z does |
    | `RedoChange` | makes it again, as Ctrl+Y does |
</div>

The two print no line which starts with `MapEdit:`. `MapInfo` prints where the history stands: `history="11 13"` means that 11 of its 13 steps are applied. Each edit is one step, and so is a whole change list.

## Finding Names

<div align="center">
    | Command   | Arguments         | Kind | What It Does |
    |:----------|:------------------|:----:|:----|
    | `MapList` | `<kind> [<path>]` | read | prints what the panels of the map editor offer, sorted by name |
</div>

<div align="center">
    | Kind Of List  | What It Prints |
    |:-------------:|:----|
    | `entitytypes` | the types of entity which `MapEntityCreate` can make |
    | `models`      | model files |
    | `trees`       | tree definitions, which give a tree its model and its scale |
    | `cliffs`      | cliff definitions |
    | `textures`    | textures of the ground, each with its normal map |
    | `materials`   | material files |
    | `foliage`     | textures of grass and other foliage |
    | `skies`       | the skins of a model for the sky, which the game does not have; `MapList materials /world/sky` prints the materials for the sky |
    | `sounds`      | sound files |
    | `effects`     | effect files |
    | `brushes`     | the brushes of the tools |
    | `settings`    | the settings which are saved with the map, with their values |
</div>

With a path, a list of files holds only the files in that directory and in the ones below it:

```
MapList models /world/props/trees
MapEdit: item name="/world/props/trees/bt1_desert/model.mdf"
MapEdit: item name="/world/props/trees/bt1_swamp/death/model.mdf"
```
