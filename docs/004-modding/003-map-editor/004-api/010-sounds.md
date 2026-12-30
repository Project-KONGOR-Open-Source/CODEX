---
sidebar_position: 10
id: sounds
title: Sounds
description: Map Editor API Sounds
slug: ./sounds
---

# Sounds

A sound is a point on the map which plays a sound file again and again, such as the water of a river or the birds of a forest. Players hear it while their screen is near it, also where the fog of war hides the map. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

<div align="center">
    | Command          | Arguments                                                                                  | Kind  | What It Does |
    |:-----------------|:-------------------------------------------------------------------------------------------|:-----:|:----|
    | `MapSoundCreate` | `<x> <y> <z> <sound> <volume> <falloff> <min-loop-delay> <max-loop-delay> [<index>]`         | edit  | makes a new sound |
    | `MapSoundSet`    | `<index> <x> <y> <z> <sound> <volume> <falloff> <min-loop-delay> <max-loop-delay>`           | edit  | gives a sound new values, all of them at once |
    | `MapSoundDelete` | `<index>`                                                                                  | edit  | deletes a sound |
    | `MapSoundShow`   | `[<index>]`                                                                                | read  | prints all sounds of the map, one line for each, or only the one with this index |
    | `MapExpectSound` | the same as `MapSoundSet`                                                                  | check | checks that the sound with this index has these values |
    | `MapExpectSound` | `<index> absent`                                                                           | check | checks that the map has no sound with this index |
</div>

These two lines put water into the middle of a new map, which `MapNew example 5 64` makes, and birds beside it. The water plays without a pause, and the birds pause for 4 to 12 seconds before they sing again:

```
MapSoundCreate 1024 1024 100 /shared/sounds/ambiance/environment/water/water_1.ogg 1 1200 0 0
MapSoundCreate 1600 1024 200 /shared/sounds/ambiance/environment/birds/legion_bird_%.ogg 0.8 1500 4000 12000
```

The response has the index of the new sound after the name of the command, and every command which changes the sound takes it. This is the response to the first line:

```
MapEdit: ok MapSoundCreate 0 index="0" position="1024.0000 1024.0000 100.0000" sound="/shared/sounds/ambiance/environment/water/water_1.ogg" volume="1.0000" falloff="1200.0000" minloopdelay="0" maxloopdelay="0" history="1"
```

`MapSoundShow` prints both sounds, and `sounds` in its last line says how many there are:

```
MapSoundShow
MapEdit: sound index="0" position="1024.0000 1024.0000 100.0000" sound="/shared/sounds/ambiance/environment/water/water_1.ogg" volume="1.0000" falloff="1200.0000" minloopdelay="0" maxloopdelay="0"
MapEdit: sound index="1" position="1600.0000 1024.0000 200.0000" sound="/shared/sounds/ambiance/environment/birds/legion_bird_%.ogg" volume="0.8000" falloff="1500.0000" minloopdelay="4000" maxloopdelay="12000"
MapEdit: ok MapSoundShow sounds="2"
```

`MapSoundSet` responds with all values from before it as `was` and after it as `now`, in the order of its arguments, and `MapSoundDelete` with the values of the deleted sound, in the form of `MapSoundCreate`.

## The Values Of A Sound

<div align="center">
    | Value                              | What It Means |
    |:-----------------------------------|:----|
    | `x`, `y`, `z`                      | where the sound is, in game units; `ground` for `z` stands for the height of the ground at this place, and `keep`, which only `MapSoundSet` takes, for the height which the sound already has; `x` and `y` have to lie on the map |
    | `sound`                            | the sound file, as `MapList sounds` prints it |
    | `volume`                           | how loud the sound is where it is, from 0 to 1 |
    | `falloff`                          | the distance from the sound at which it can no longer be heard; more than 0 |
    | `min-loop-delay`, `max-loop-delay` | the shortest and the longest pause after the file has ended, in milliseconds; the shortest cannot be longer than the longest, and 0 for both plays the file without a pause |
    | `index`                            | the number of the sound; without it, `MapSoundCreate` takes the lowest number which is free; a number which another sound has is refused |
</div>

The pauses are whole numbers. All other values have up to four decimals. A falloff which would change when the map is opened again is [refused](/docs/modding/map-editor/api/conventions#numbers).

## Which File To Choose

`MapList sounds /shared/sounds/ambiance` prints the files which were made for maps, such as water, wind, birds, and insects. Without a directory, `MapList sounds` prints every sound file of the game, which is a very long list.

A `%` in the name of a file stands for the numbers from 1 up. There are `legion_bird_1.ogg`, `legion_bird_2.ogg`, and more, so `legion_bird_%.ogg` plays one of them, picked at random each time the sound starts again after a pause. With 0 for both pauses, the game picks one file and repeats it, so give such a sound a pause.

Most names of sounds in the maps of the game end in `.wav`. Where the game has no such file, it plays the `.ogg` file with the same name, so both endings work.

## Good To Know

- **The distance is measured on the map,** from the middle of the player's screen to the sound. The height of a sound does not make it louder or quieter. The sound is loudest where it is, and gets quieter evenly up to its falloff.
- **The game plays a sound at half its volume,** and the map editor plays it at its full volume. The map editor measures the distance from its camera, so a sound with a small falloff can be silent there although it is in view.
- **The map editor plays the sounds only while the tool for sounds is selected.** `MapToolSelect sound` selects it. The tool also shows each sound as a small model, with a ring around it at the distance of its falloff.
- **A sound needs a file.** `MapSoundCreate` and `MapSoundSet` refuse a name for which the game has no file. The tool for sounds makes a sound without a file, which stays silent until its panel gets a name, and some maps of the game have names without a file as well. `MapExpectSound` takes such a name as it is printed, with `NULL` for no name, and `MapSoundDelete` deletes such a sound. `MapSoundSet` changes it only together with a name which has a file.
- **When a sound is deleted,** the other sounds keep their indexes. The next sound which is made without an index gets the one which is free.
- **The background sound of the whole map** is not one of these sounds. [`MapVar`](/docs/modding/map-editor/api/settings) sets it with `cg_worldAmbientSound`, and its volume with `cg_worldAmbientSoundVolume`.
- **In a change list,** `MapSoundCreate` needs the index as its last value, and a line before it has to check that this index is `absent`. Before `MapSoundSet` and `MapSoundDelete`, a line has to check the values of the sound:

```
MapExpectSound 2 absent
MapSoundCreate 400 1024 100 /shared/sounds/ambiance/environment/weather/storm.ogg 0.5 900 0 0 2
MapExpectSound 0 1024 1024 100 /shared/sounds/ambiance/environment/water/water_1.ogg 1 1200 0 0
MapSoundDelete 0
```
