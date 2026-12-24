---
sidebar_position: 1
id: landing-page
title: Modding
description: Modding Landing Page
slug: ./landing-page
---

# Modding

This section covers how to extend Heroes Of Newerth with bots and maps of your own.

The bots are the computer-controlled players of the game. They are written in Lua, and anybody who knows a little Lua can change them or add one:

- [Overview](/docs/modding/bots/overview): what a bot is made of, what the match server loads, and what a bot is allowed to know
- [Writing A Bot](/docs/modding/bots/writing-a-bot): the smallest complete bot, and the rules that every script lives by
- [Testing Bots](/docs/modding/bots/testing-bots): how to try a script, how to play many matches quickly, and what the results prove
- [Bot Logic API](/docs/modding/bots/api/conventions): every call that a bot's script can make, one page for each kind of object

The map editor changes the maps of the game, and makes new ones. Apart from its tools, it has commands which make exact edits, by hand or from a script:

- [Overview](/docs/modding/map-editor/overview): how to open the map editor, make a first edit, and keep your maps
- [Using The Control Plane](/docs/modding/map-editor/control-plane): how a script or a program sends commands to the map editor, with examples in PowerShell and C#
- [Example: A Ring Of Trees](/docs/modding/map-editor/ring-of-trees): a whole script, step by step
- [Map Editor API](/docs/modding/map-editor/api/conventions): every command of the map editor, one page for each kind of work
