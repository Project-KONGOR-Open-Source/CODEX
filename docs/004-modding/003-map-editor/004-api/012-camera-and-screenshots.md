---
sidebar_position: 12
id: camera-and-screenshots
title: Camera And Screenshots
description: Map Editor API Camera And Screenshots
slug: ./camera-and-screenshots
---

# Camera And Screenshots

These commands show you an edit, or show it to somebody who is not at the screen. The column "Kind" uses the words from the [Conventions](/docs/modding/map-editor/api/conventions#the-commands).

## Camera

<div align="center">
    | Command         | Arguments                                | Kind    | What It Does |
    |:----------------|:-----------------------------------------|:-------:|:----|
    | `MapLookAt`     | `<x> <y> [<distance> [<pitch> [<yaw>]]]` | control | points the camera at a place on the ground |
    | `MapCameraSet`  | `<x> <y> <z> <pitch> <roll> <yaw>`       | control | puts the camera at a position, with these angles |
    | `MapCameraShow` |                                          | read    | prints where the camera is, and what it looks at |
</div>

- **The pitch** of `MapLookAt` goes from -90, which looks straight down, up to but not including 0. A pitch closer to 0 looks further towards the horizon.
- **What you leave out** comes from the camera of the map editor: the distance is the setting `le_camDistance`, and the pitch is the setting `le_camPitch`. The yaw is 0.
- **The camera jumps** to its new place at once.

## Screenshots And Tools

<div align="center">
    | Command         | Arguments       | Kind    | What It Does |
    |:----------------|:----------------|:-------:|:----|
    | `MapScreenshot` | `<file> [tool]` | control | writes a picture of the map, without the panels of the map editor |
    | `MapToolSelect` | `<tool\|none>`  | control | selects a tool and shows its panels, as a click on its button does, or leaves the tool with `none` |
    | `MapLogoClose`  |                 | control | closes the logo which covers the map when the map editor starts |
</div>

- The picture goes into the `screenshots` directory in the map editor's [user directory](/docs/modding/map-editor/control-plane#the-user-directory), and the response names the file.
- The file name has lower case letters, digits, `_`, `-`, and `.` only, and ends in `.png` or `.jpg`. A picture never replaces another one, so choose a new name each time.
- With `tool`, the picture also shows the markers of the tool which is selected. `MapToolSelect blocker` selects the tool "Blockers", and `MapToolSelect tiledef` the tool "Tile Defs". A name which no tool has is refused, and the response lists all names.
- `MapToolSelect` is refused while somebody paints or drags with a tool. So is `MapScreenshot` without `tool`, because it leaves the tool for the picture. A drag with the tools for occluders and for the nodes of the bots does not stop the picture, and the picture ends the drag.

## The Bounds Of The Player's View

<div align="center">
    | Command                 | Arguments                       | Kind  | What It Does |
    |:------------------------|:--------------------------------|:-----:|:----|
    | `MapCameraBounds`       | `<left> <top> <right> <bottom>` | edit  | sets the part of the map in which players can move their view, in game units |
    | `MapExpectCameraBounds` | `<left> <top> <right> <bottom>` | check | checks that the bounds have these values |
</div>

The bounds can go past the edges of the map, by up to half the width of the map. [`MapSetting camerabounds`](/docs/modding/map-editor/api/settings) sets them as well.
