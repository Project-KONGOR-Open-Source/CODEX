---
sidebar_position: 1
id: overview
title: Overview
description: Bots Overview
slug: ./overview
---

# Overview

A bot is a player whose hero is controlled by a Lua script instead of a person. The script runs on the match server, not on anybody's game client. The match server asks it in every frame what to do, and carries out its orders through the same checks as the orders which a player's client sends.

## Where The Scripts Live

The scripts of the bots which ship with the game are public, in the [BOTS](https://github.com/Project-KONGOR-Open-Source/BOTS) repository on GitHub. Anybody can read them, start a bot of their own from them, and open a pull request with an improvement:

- `source` holds what ships with the game: the bots, and the texts which describe them in the menus
- `scripts` holds the tools for [trying a script and for playing many matches](/docs/modding/bots/testing-bots)

## How Bots Fit Together

A match server runs two kinds of script:

- a **bot brain** for each bot, which controls that bot's hero, and every other unit which the bot commands
- a **team brain** for each team that has bots, which controls no unit, and lets the bots of a team work together, for example by sharing out the lanes

```mermaid
flowchart LR
    Server[Match Server] --> LegionTeam[Legion Team Brain]
    Server --> HellbourneTeam[Hellbourne Team Brain]
    LegionTeam <--> LegionBots[Legion Bot Brains]
    HellbourneTeam <--> HellbourneBots[Hellbourne Bot Brains]
```

Apart from the string table, the files which make up a bot live under `/bots/` in the game's files, and under `source/bots/` in the BOTS repository:

<div align="center">
    | File                                  | Purpose |
    |:-------------------------------------:|:----|
    | bot definition, `*.bot`               | introduces a bot to the game: its name, its hero, and the script to run |
    | root script, `*.lua`                  | the script which a definition names, and which the match server runs for each bot |
    | library, `*.lua`                      | a script which root scripts run themselves, to share code between bots |
    | team definition and team script       | the same pair for a team brain, with a definition which names no hero |
    | map data, `*.botmetadata`             | places on a map, with their properties and the links between them, for the [BotMetaData](/docs/modding/bots/api/bot-meta-data) calls |
    | string table, `interface_bots_en.str` | the descriptions of the bots, which the game client shows in its menus |
</div>

## What Is Loaded, And When

1. **When the match server starts,** it reads every `*.bot` file under `/bots/`, in every sub-folder. No script runs yet.
2. **When a bot is added to a match,** the match server looks up the definition with the bot's name, and runs its root script. The root script runs the libraries which it needs.
3. **When a bot is added whose team brain is not running yet,** the match server runs that team brain's script. A bot's definition names its team brain, or leaves the choice to the setting `sv_defaultTeamBotName`, so the bots of a team usually share one.
4. **When the heroes are chosen,** a game mode can give a bot another hero than the one in its definition, for example a random one. The bot then gets the script of a bot which is made for that hero. If there is none, it has no script and does nothing.

A root script runs once for each bot, so two bots with the same definition run the same file twice, each with an `object` of its own. [Writing A Bot](/docs/modding/bots/writing-a-bot#how-scripts-share-one-lua-state) explains what the two share all the same.

## What Happens In Each Frame

The match server simulates a match in frames of equal length, `svr_gameFPS` of them in each second of the match. While the heroes are on the map, which is from the time before the first creeps until the time after the match has been decided, every frame goes like this:

1. The match server collects the units around each bot's hero.
2. The team brains think, Legion's first.
3. The bot brains think, one after another. Each bot first gets the events which happened to its hero.
4. The units act: they walk, attack, and use abilities.

The bots think before the units act, so a bot sees the result of an order, or of a hit, one frame later.

Bots do not think during hero selection or while the match is paused. The setting `sv_botFrameDistribution` can spread the bots over several frames, so that each bot thinks in only one of them.

## Where Your Own Scripts Go

Your own bots, and your changes to the ones which ship with the game, go into the match server's `KONGOR/extensions` folder, which is there for mods. It has the same folder structure as the game's files, and a file in it takes the place of the released one with the same path: `KONGOR/extensions/bots/heroes/glacius_main.lua` is used instead of `/bots/heroes/glacius_main.lua`. Nothing has to be packed, and [COMPEL](/docs/utilities/compel) keeps the folder as it is when it brings a match server up to date. [Testing Bots](/docs/modding/bots/testing-bots) describes the tool which copies the scripts of a checkout there.

The game client has its own copy of the definitions, and lists the bots in its menus from there. A bot whose definition only the match server has can play, but does not appear in the menus.

## The Scripts Which Ship With The Game

Every hero has a script in the `heroes/` folder of the BOTS repository's `source/bots/`, which says how the hero learns its abilities, what it buys, and how it uses its abilities. What the heroes have in common is in the shared library: `core.lua` holds the helpers, `behaviorlib.lua` holds behaviours such as attacking creeps, harassing, and retreating, and `botbraincore.lua` runs the behaviour which wants to act the most. The team brain in `teambot/` shares out the lanes, and decides when the team groups up, pushes, and defends.

The `brain/` folder beside them holds a new brain, which is meant to replace these scripts for all heroes once it is finished.

Each human player can also hand the control of additional units to a helper script, the one in `aiunitcontrol/`. The helper is a bot brain too, but it is not one of the bots of the match.

## What A Bot May Know

The API has one rule: **a call gives a bot only what a player on its team could see or look up.** A bot can ask about an enemy which its team sees, and gets nothing about one in the fog of war. It gets the enemy's level and score in either case, since the scoreboard shows them to everybody. It never gets the cooldowns of an enemy's abilities, since no player sees them.

Every page of the API says for each call which part of the rule applies to it, with the words which the [Conventions](/docs/modding/bots/api/conventions#what-a-call-answers) define. A bot does not need to check the rule itself, but it has to expect that a call returns nothing.

## Levels

Each bot plays at a level of its own, from 1, the easiest, to 5, the hardest. The level reaches the script as `nDifficulty` in [`onthink`](/docs/modding/bots/api/callbacks-and-events#onthink), and it is up to the script to play accordingly, since the match server gives no bot more gold, more experience, or more knowledge for its level.

A bot's level is set where the bot is added, as its name with the level after an `@`, for example `GlaciusBot@3`. A bot without a level of its own plays at the level of the match. The team brain reads the highest level among the bots of its team.
