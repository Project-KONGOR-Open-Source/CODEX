---
sidebar_position: 11
id: settings
title: Settings
description: Map Editor API Settings
slug: ./settings
---

# Settings

The settings of a map are its name, the size of its teams, its music, and its bounds, and also how it looks: the colour of the sun, the clouds, and the sky. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

<div align="center">
    | Command            | Arguments                         | Kind  | What It Does |
    |:-------------------|:----------------------------------|:-----:|:----|
    | `MapSetting`       | `<setting> <value> [<value> …]`   | edit  | sets a setting of the map itself, such as its name |
    | `MapVar`           | `<variable> <value> [<value> …]`  | edit  | sets a variable of the map's look, such as the colour of the sun |
    | `MapSettingsShow`  |                                   | read  | prints all settings and all variables, as the map's file holds them |
    | `MapExpectSetting` | the same as `MapSetting`          | check | checks that a setting has this value |
    | `MapExpectVar`     | the same as `MapVar`              | check | checks that a variable has this value |
</div>

These lines give a name, teams of five, and two pieces of music to a new map, which `MapNew example 5 64` makes, and turn on the shadows of the clouds:

```
MapSetting name "The Old Forest"
MapSetting maxplayers 5
MapSetting music /music/grimm/track_01.mp3 /music/grimm/track_02.mp3
MapVar gfx_clouds true
```

The responses say what each of them was before:

```
MapEdit: ok MapSetting name was="untitled" now="The Old Forest" history="1"
MapEdit: ok MapSetting maxplayers was="2" now="5" history="2"
MapEdit: ok MapSetting music was="NULL" now="/music/grimm/track_01.mp3 /music/grimm/track_02.mp3" history="3"
MapEdit: ok MapVar gfx_clouds was="false" now="true" history="4"
```

## The Settings Of The Map

<div align="center">
    | Setting             | Values                                                      | What It Does In The Game |
    |:--------------------|:------------------------------------------------------------|:----|
    | `name`              | a text, which cannot be empty                               | the name of the map |
    | `maxplayers`        | 2 to 32                                                     | the number of players in one team, not in the whole match |
    | `gamebounds`        | `<left> <top> <right> <bottom>`, in game units              | the part of the map which units cannot leave; it lies on the map |
    | `camerabounds`      | `<left> <top> <right> <bottom>`, in game units              | the part of the map in which players can move their view; it can go past the edges of the map, by up to half the width of the map |
    | `tiledbounds`       | `true` or `false`                                           | whether the property `outofbounds` of an [area](/docs/modding/map-editor/api/areas) works; with `false`, it does nothing |
    | `minimappadding`    | `<top> <right> <bottom> <left>`, as parts of the minimap    | how much room the icons leave free at each side of the minimap |
    | `music`             | one file or more, or `NULL` for none                        | the music which plays during a match; a single file is repeated |
    | `musicshuffle`      | `true` or `false`                                           | whether the pieces of music play in a random order |
    | `modifiers`         | names with commas between them, or `NULL`                   | turns on special rules of the game, such as `caldavar_map` |
    | `lanes`             | names with commas between them, or `NULL`                   | the lanes which the game offers to the players, such as `top,middle,bottom` |
    | `dev`               | `true` or `false`                                           | marks a map which is not finished: the lists of maps do not show it, and public servers do not accept it |
    | `image`             | a file, or `NULL`                                           | nothing |
    | `minplayersperteam` | 0 to 8                                                      | nothing |
    | `groundlevel`       | a height                                                    | nothing |
</div>

- **The last three** are saved with the map, but the game does not use them.
- **`modifiers` and `lanes`** have a comma between two names and no space, because a space becomes a part of the name.
- **`music`** takes files which the game has, and `MapList sounds /music` prints them. A name with a `%`, which stands for numbered files in a sound of the map, is refused here. Some maps of the game name files which the game no longer has. `MapExpectSetting` takes such a name as it is printed.
- **`size`, `scale`, `texeldensity`, `cliffsize`, and `texturescale`** are chosen when `MapNew` makes the map. `MapSettingsShow` prints them and `MapExpectSetting` checks them, but `MapSetting` cannot change them.
- **[`MapCameraBounds`](/docs/modding/map-editor/api/camera-and-screenshots#the-bounds-of-the-players-view)** does the same as `MapSetting camerabounds`.

## The Look Of The Map

`MapList settings` prints all variables. These are the ones which most maps need:

<div align="center">
    | Variables                                                         | Values                        | What They Change |
    |:------------------------------------------------------------------|:------------------------------|:----|
    | `scene_terrainSunColor`, `scene_terrainAmbientColor`              | red, green, and blue          | the light of the sun on the ground, and the light where the sun does not shine |
    | `scene_entitySunColor`, `scene_entityAmbientColor`                | red, green, and blue          | the same for the models, such as trees, buildings, and heroes |
    | `tod_terrainSunColor1` to `tod_terrainSunColor4`, and so on       | the same as above             | the same light in a match, for each time of the day |
    | `scene_sunAltitude`, `scene_sunAzimuth`                           | degrees                       | how high the sun stands, and from which side it shines |
    | `scene_drawSkybox`                                                | `true` or `false`             | whether the map has a sky |
    | `scene_skyboxMaterial`                                            | a material                    | the picture of the sky |
    | `scene_skyColor`                                                  | red, green, blue, and alpha   | the colour which tints the sky |
    | `gfx_clouds`                                                      | `true` or `false`             | the shadows of clouds which move over the ground |
    | `gfx_cloudScale`, `gfx_cloudSpeedX`, `gfx_cloudSpeedY`            | numbers                       | how large these shadows are, and how fast they move |
    | `gfx_fogType`                                                     | 0 to 4                        | how the fog gets thicker with the distance; 0 is no fog |
    | `cg_worldAmbientSound`, `cg_worldAmbientSoundVolume`              | a sound file, and 0 to 1      | the background sound of the whole map, and how loud it is |
</div>

### Colours In A Match

:::info
    The map editor and the game do not show the same colours. The map editor shows the variables which start with `scene_`. In a match, the light changes with the time of the day, and the game takes it from the variables which start with `tod_`.
:::

Each of these variables exists four times, and the number at its end is the time of the day:

<div align="center">
    | Number | Time Of The Day |
    |:------:|:---------------:|
    | 1      | day             |
    | 2      | sunset          |
    | 3      | night           |
    | 4      | sunrise         |
</div>

To give the nights of a map a blue light, look at the colour in the map editor first, and then set it for the match:

```
MapVar scene_terrainSunColor 0.2 0.3 0.6
MapVar tod_terrainSunColor3 0.2 0.3 0.6
```

This also applies to `scene_terrainAmbientColor`, `scene_entitySunColor`, `scene_entityAmbientColor`, `scene_brightMin`, `scene_brightMax`, and `scene_brightScale`. When you choose a time of the day in the panel of the map editor, it copies the colours of this time to the `scene_` variables, and they are saved with the map.

### Sky, Fog, And Clouds

- **The sky** is a picture on all sides of the map. Players mostly look down, so they see it past the edges of the map, which are black without a sky. `MapList materials /world/sky` prints the materials for it. A new map has the name of a material which the game does not have, so its sky stays black until you choose another one:

```
MapVar scene_skyboxMaterial /world/sky/legion/legion.material
MapVar scene_drawSkybox true
```

- **The other variables of the sky** do nothing, because the game has no models for them. These are the ones for the moon, the lightning, the wind, the picture of the sun, and the clouds in the sky.
- **Fog is made with entities** of the type `Prop_Fog`, which have the colour, the thickness, and the distances of the fog around them. `gfx_fogType` has to be more than 0. The variables `gfx_fogColor`, `gfx_fogNear`, `gfx_fogFar`, `gfx_fogDensity`, and `gfx_fogScale` do nothing.
- **Not every player sees the shadows of the clouds.** They are drawn with Direct3D 9, and not with OpenGL 2.

## Good To Know

- **The rules of a match are not here.** Gold, experience, and the time until a hero is back are in the file `map_settings.cfg`, which is a part of the map, and these commands do not change it.
- **Some large numbers with decimals are refused,** because they would come back a little different when the map is opened again. The response gives a number close to it which works, and [Numbers](/docs/modding/map-editor/api/conventions#numbers) explains it.
- **The background sound** plays in the map editor while the tool for sounds is selected. Select the tool again to hear a new one. A name for which the game has no file is refused, and `NULL` stands for no sound.
- **Foliage on steep ground:** `vid_foliageMaxSlope` is the steepest ground on which foliage grows. A new value shows when the map is opened again, or where the ground is changed next.
- **In a change list,** a line has to check a setting or a variable before another line changes it, also in a list for a new map:

```
MapExpectSetting maxplayers 5
MapSetting maxplayers 3
MapExpectVar gfx_clouds true
MapVar gfx_clouds false
```
