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
    An import and a delete save the whole map at once, with all edits which were not saved yet. `UndoChange` does not take the import or the delete back. It still takes back the edits before them, but only in the open map, and the map's file keeps them until you save again. Copy the map's file first if you want to be able to go back.
:::

## Good To Know

- **`<file>`** starts with `~/` for a file in your user directory, or with `/` for a file of the game. A path such as `C:\Pictures\sky.tga` is refused, and the response says where your user directory is.
- **A material, a model, or a sound of the game** can be imported, such as `/world/sky/legion/legion.material`, but a picture of the game cannot.
- **`<map-path>`** is the path under which the game looks for the file, and starts with `/`. It can have letters without accents, digits, spaces, and most signs, but none of `\ : * ? " < > | [ ]`. No name in it starts with a full stop, or ends with a full stop or a space. It is saved in lower case, and a path with a space goes into double quotes.
- **To replace a file of the game** in this map, use exactly the path which the game uses, with the same ending. A sound whose path ends in `.wav` can also be replaced with an `.ogg` file of the same name, if the game itself has no `.wav` file under this path.
- **A texture for the ground** has to be a `.tga` file, and so does its path.
- **A map which comes with the game** stays as it is. The import goes into a map of yours, as [Keeping Your Maps](/docs/modding/map-editor/overview#keeping-your-maps) explains, and the response names it.
- **A new map** which `MapNew example 5 64` made is saved as `map_example` by an import, or as `map_example_2` if you have that one already. If the name of the new map starts with `map_` itself and a saved map has this name, the import is refused, so give the new map another name.
- **A finished map** in `KONGOR/extensions` which has the same name as the map to be saved stops the import, because the game would open the finished one in its place. The response names it.
- **A file which the map editor has not read yet is used at once,** as the sound above is. What it has read already, such as a texture on the ground, keeps its old look until you open the map again with `MapLoad` and the name from the response.
- **These commands are typed or sent one at a time.** A [change list](/docs/modding/map-editor/api/change-lists) does not take them.

## A Minimap Of Your Own

The game draws the minimap of a map from the colours of its ground. A map can bring a picture instead:

1. Open the map, here `map_lava_lake`, and write its minimap into a file. The file goes into the `minimaps` directory in your user directory. It has the colours of the minimap in the map editor, which are darker than those in a match:

    ```
    MapMinimapExport lake.tga
    ```

2. Paint on it with a program which can save a `.tga` file of 24 bits without compression, and keep its size.
3. Put it into the map. The path has the name of the map, with `map_`:

    ```
    MapImportFile ~/minimaps/lake.tga /maps/map_lava_lake/minimap.tga
    ```

The picture shows in a match, and not in the map editor.

The game looks for the picture under the name of the map. When you save the map under another name, import the picture under the new name as well. For a [finished map](/docs/modding/map-editor/overview#when-the-map-is-finished), also import it under the name without `map_`, here `/maps/lava_lake/minimap.tga`, before you move the file. A map can have it under both names.

With a name which ends in `.png`, `MapMinimapExport` writes a `.png` file instead, for showing the map to somebody. The rest of the name follows the same rules as that of [`MapScreenshot`](/docs/modding/map-editor/api/camera-and-screenshots#screenshots-and-tools), and a file is never replaced.

## The Rules Of A Map

How much gold and experience players get, how long they wait to come back, and how long a day lasts are in a text file called `map_settings.cfg`. The match server runs each line of it as a console command when it opens the map. Every map of the game brings one, and a new map has none.

To change the rules of a map:

1. Choose the map whose rules you want to start from. This can be your own map, if `MapImportedFiles` prints `/map_settings.cfg` for it, or a map of the game, such as `game/maps/caldavar.s2z` in the game client's directory. Open its file with a program for `.zip` files, and copy `resources/map_settings.cfg` out of it into your user directory.
2. Change the values in a text editor. With these lines, no player can buy back their hero, and the second one is for matches with the casual option:

    ```
    Set "hero_buyBackNumAllowed" "0"
    Set "hero_buyBackNumAllowed_Casual" "0"
    ```

3. Put the file back:

    ```
    MapImportFile ~/map_settings.cfg /map_settings.cfg
    ```

## A Damaged Map

When the file of a map is damaged, `MapLoad` still opens the map, and names everything in it which is damaged:

```
MapEdit: damaged file="heightmap"
MapEdit: damaged file="resources/sounds/waterfall.ogg"
```

This includes a file which can still be read but whose checksum is wrong. A name which starts with `resources` is a file which the map brings. Its path for the commands is the rest of the name, here `/sounds/waterfall.ogg`. Any other name, such as `heightmap`, is a part of the map itself, or a file which another program has put there, such as `readme.txt`. The line `MapEdit: damaged list="incomplete"` means that the list of the files in the map is damaged, so other files can be lost which are not named. It also appears when two files have the same name apart from capital letters, because the game reads only the first of them.

As long as something is damaged, the map editor does not save the map over its own file, because the damaged part would be lost for good. `MapSave` under the same name is refused, and so is an import or a delete after which something would still be damaged. The response names the damaged files and the reason. There are three ways to continue, and the first two are for files which the map brings:

- **Import the damaged file again** under the same path, if it is the only one.
- **Delete the damaged files,** all of them with a single `MapDeleteImportedFile`.
- **Save the map under another name** with `MapSave`. This works for every kind of damage, also for a part of the map itself. The old file stays as it is, until you save a map under the old name, which replaces the file as for any other map.

The response to such a save names what the new map lacks:

```
MapEdit: leftout file="heightmap"
MapEdit: leftout file="resources/sounds/waterfall.ogg"
```

Without its `heightmap`, the new map has flat ground. A part of the map which can still be read is saved as it was read, so it is not named here. The line `MapEdit: leftout list="incomplete"` stands for files which could not be named.
