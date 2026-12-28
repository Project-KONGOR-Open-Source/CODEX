---
sidebar_position: 3
id: entities
title: Entities
description: Map Editor API Entities
slug: ./entities
---

# Entities

An entity is anything which stands on the map: a tree, a rock, a building, a shop, or the place where creatures appear. Each one has an index, by which the commands name it. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

## Reading

<div align="center">
    | Command           | Arguments                   | Kind | What It Does |
    |:------------------|:----------------------------|:----:|:----|
    | `MapEntityShow`   | `<index>`                   | read | prints everything which is saved about the entity |
    | `MapEntitiesNear` | `<x> <y> <radius> [<type>]` | read | prints the entities around a point, the nearest first; with a type, only the ones of that type |
</div>

```
MapEntityShow 6099
MapEdit: entity angles="0.0000 0.0000 204.8000" index="6099" model="/world/props/d_base/legion_boulders/model.mdf" name="" position="7983.5518 8223.2959 -22.5003" scale="1.7297" seed="0" skin="default" team="0" type="Prop_Static"
MapEdit: entitystate index="6099" linked="1"
MapEdit: ok MapEntityShow 6099
```

The line `entitystate` is about the map editor and not about the map: `linked` is 1 when the entity can be clicked.

## Changing

<div align="center">
    | Command           | Arguments                                                           | Kind    | What It Does |
    |:------------------|:--------------------------------------------------------------------|:-------:|:----|
    | `MapEntityCreate` | `<type> <model> <x> <y> <z> <pitch> <roll> <yaw> <scale> [<index>]` | edit    | makes an entity |
    | `MapEntityMove`   | `<index> <x> <y> <z>`                                               | edit    | sets the position |
    | `MapEntityRotate` | `<index> <pitch> <roll> <yaw>`                                      | edit    | sets the angles |
    | `MapEntityScale`  | `<index> <scale>`                                                   | edit    | sets the scale |
    | `MapEntitySet`    | `<index> <key> <value>`                                             | edit    | sets any other field |
    | `MapEntityDelete` | `<index>`                                                           | edit    | deletes the entity |
    | `MapEntitySelect` | `<index> [<index> …]`, or `none`                                    | control | selects these entities and no others, as clicking them does, or selects nothing |
</div>

### Making An Entity

- **The type** is one of those which `MapList entitytypes` prints.
- **The index** can be left out, and the entity then gets the lowest one which is free. In a change list it has to be given. One which you give has to be free, and it can only be higher than the highest one on the map up to a limit, which the response names if you pass it.
- **The height** can be `ground`, which stands for the height of the ground at that place, or `keep`. For `MapEntityMove`, `keep` leaves the height as it is, and for `MapEntityCreate` it means the same as `ground`. A change list takes only numbers.
- **Creatures, buildings, and other units** have a model and a scale of their own, so give `-` for both:

```
MapEntityCreate Creep_LegionMelee - 1000 1000 ground 0 0 0 -
```

The model, the skin, and the scale of a unit cannot be changed, because the map editor would replace them the next time it loads the map.

### Setting A Field

`MapEntitySet` sets the fields which have no command of their own:

<div align="center">
    | Key              | What It Is |
    |:----------------:|:----|
    | `name`           | a name for the entity |
    | `team`           | the number of the team which the entity belongs to |
    | `type`           | the type |
    | `model`          | the model |
    | `skin`           | the skin, which is a variant of the model |
    | `seed`           | a number which is saved with the entity |
    | `treedefinition` | for a tree, the definition which gives it its model and its scale |
    | any other key    | a property which only some types have, such as `target0`, which names the unit that a camp of neutral creatures shows |
</div>

```
MapEntitySet 6099 name "the old rock"
MapEdit: ok MapEntitySet 6099 name was="NULL" now="the old rock" history="4"
```

- Keys are in lower case.
- When a field changes others with it, the response names them too. A tree definition also changes the model, and the scale if the old one does not suit it.
- The map does not save which definition a tree came from, only the model and the scale which it got from it.
- A field which was set can be emptied with `""`, but only `UndoChange` takes it away again.

## Checking

<div align="center">
    | Command                | Arguments                                                         | Kind  | What It Does |
    |:-----------------------|:------------------------------------------------------------------|:-----:|:----|
    | `MapExpectEntity`      | `<index> <type> <model> <x> <y> <z> <pitch> <roll> <yaw> <scale>` | check | checks that the entity exists and has these values |
    | `MapExpectEntity`      | `<index> absent`                                                  | check | checks that no entity has the index |
    | `MapExpectEntityField` | `<index> <key> <value>`                                           | check | checks that a field, as `MapEntitySet` names it, has the value |
</div>

A check which fails explains what it found:

```
MapEdit: error MapExpectEntityField 6099: found name "the old rock", expected "another"; nothing was changed
```
