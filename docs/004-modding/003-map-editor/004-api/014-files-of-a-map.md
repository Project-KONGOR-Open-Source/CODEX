---
sidebar_position: 14
id: files-of-a-map
title: Files Of A Map
description: Map Editor API Files Of A Map
slug: ./files-of-a-map
---

# Files Of A Map

A map can bring files of its own, such as a texture, a sound, a model, or a picture for the minimap. They are stored in the map's own file, so whoever gets the map gets them too. While the map is open, the game uses such a file in place of its own file with the same path, and no other map changes. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

<div align="center">
    | Command                 | Arguments                   | Kind    | What It Does |
    |:------------------------|:----------------------------|:-------:|:----|
    | `MapImportFile`         | `<file> <map-path>`         | control | puts a file into the map, and saves the map |
    | `MapDeleteImportedFile` | `<map-path> [<map-path> …]` | control | takes one file or more out of the map again, and saves the map |
    | `MapImportedFiles`      |                             | read    | prints the files which the map brings, one line for each, with their sizes in bytes |
    | `MapMinimapExport`      | `<file>`                    | control | writes a picture of the minimap, with one pixel for each tile |
</div>

This puts a sound of yours into a map and plays it in the middle. Copy the file into the map editor's [user directory](/docs/modding/map-editor/control-plane#the-user-directory) first, which `~/` stands for:

```
MapNew example 5 64
MapImportFile ~/waterfall.ogg /sounds/waterfall.ogg
MapEdit: ok MapImportFile saved the whole map path="/sounds/waterfall.ogg" was="NULL" now="48213" name="map_example" archive="<game-client-directory>/game/maps/map_example.s2z"
MapSoundCreate 1024 1024 100 /sounds/waterfall.ogg 1 1200 0 0
```

`was` and `now` are the sizes in bytes of the file which was there before and of the new one. `MapImportedFiles` prints what the map has:

```
MapImportedFiles
MapEdit: importedfile path="/sounds/waterfall.ogg" size="48213"
MapEdit: ok MapImportedFiles count="1"
```

:::warning
    An import and a delete save the whole map at once, with all edits which were not saved yet. `UndoChange` does not take them back. Copy the map's file first if you want to be able to go back.
:::

## Good To Know

- **`<file>`** starts with `~/` for a file in your user directory, or with `/` for a file of the game. A path such as `C:\Pictures\sky.tga` is refused, and the response says where your user directory is.
- **`<map-path>`** is the path under which the game looks for the file. It can have letters without accents, digits, spaces, `_`, `-`, and `.`, and is saved in lower case.
- **To replace a file of the game** in this map, use exactly the path which the game uses, with the same ending. A sound whose path ends in `.wav` can also be replaced with an `.ogg` file of the same name.
- **A texture for the ground** has to be a `.tga` file, and so does its path.
- **A map which comes with the game** stays as it is. The import goes into a map of yours, as [Keeping Your Maps](/docs/modding/map-editor/overview#keeping-your-maps) explains, and the response names it.
- **Open the map again with `MapLoad` to see a new file.** What is already on the screen keeps its old look until then.
- **None of these commands** can stand in a [change list](/docs/modding/map-editor/api/change-lists).

## A Minimap Of Your Own

The game draws the minimap of a map from the colours of its ground. A map can bring a picture instead:

1. Write the drawn minimap into a file. It goes into the `minimaps` directory in your user directory:

    ```
    MapMinimapExport lake.tga
    ```

2. Paint on it with a program which can save a `.tga` file of 24 bits without compression, and keep its size.
3. Put it into the map. The path has the name of the map, with `map_`:

    ```
    MapImportFile ~/minimaps/lake.tga /maps/map_lava_lake/minimap.tga
    ```

The game looks for the picture under the name of the map. When you save the map under another name, or take `map_` off the name of a finished map, import the picture under the new name as well. A map can have it under both names.

`MapMinimapExport` also writes a `.png`, for showing the map to somebody. The file name follows the same rules as that of [`MapScreenshot`](/docs/modding/map-editor/api/camera-and-screenshots#screenshots-and-tools), and a file is never replaced.

## The Rules Of A Map

How much gold and experience players get, how long they wait to come back, and how long a day lasts are in a text file called `map_settings.cfg`. The match server runs each line of it as a console command when it opens the map. Most maps of the game bring one, and a new map has none.

To change the rules of a map:

1. Open the map's file, such as `map_caldavar.s2z`, with a program for `.zip` files, and copy `resources/map_settings.cfg` out of it into your user directory.
2. Change the values in a text editor. With this line, no player can buy back their hero:

    ```
    Set "hero_buyBackNumAllowed" "0"
    ```

3. Put the file back:

    ```
    MapImportFile ~/map_settings.cfg /map_settings.cfg
    ```

## A Damaged Map

When the file of a map is damaged, `MapLoad` prints the name of every part which cannot be read:

```
MapEdit: damaged file="resources/sounds/waterfall.ogg"
```

The map editor does not save such a map, because the file would be lost for good. Import the file again under the same path if you still have it. If you do not, delete it. If more than one file is damaged, delete all of them with a single `MapDeleteImportedFile`.
