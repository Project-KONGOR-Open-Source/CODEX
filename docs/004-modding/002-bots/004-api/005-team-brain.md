---
sidebar_position: 5
id: team-brain
title: Team Brain
description: Bot Logic API Team Brain
slug: ./team-brain
---

# Team Brain

The team brain holds what the bots of a team share, such as which lane each of them takes. It has no player and no hero, so it cannot give orders. It thinks before the bots of its team in every frame, so what it decides is ready for them.

The script of a team brain gets it as `object` while its file loads, and as the first argument of `onthink`. A bot gets the one of its own team with `HoN.GetTeamBotBrain()`. Both are the same table, so whatever the team brain puts into its `object` can be read by the bots, and the other way round.

Which script runs in it is up to the bots' definitions, as [Writing A Bot](/docs/modding/bots/writing-a-bot#adding-a-team-brain) explains.

<div align="center">
    | Call                                | Answers | What It Returns |
    |:------------------------------------|:-------:|:----|
    | `GetTeam()`                         | own     | the number of the team |
    | `CanSeeUnit(unit)`                  | own     | whether the team sees the unit, exactly as the [bot brain's](/docs/modding/bots/api/bot-brain#the-bot-and-its-player) call with this name |
    | `GetFrontOfCreepWavePosition(lane)` | own     | where the front of the team's own creeps is in a lane, as a [Vector3](/docs/modding/bots/api/vector3) |
</div>

`lane` is the name which the map gives to the lane, in capital or small letters: `'top'`, `'middle'`, or `'bottom'`. A map with fewer lanes has only some of them. The position is the point on the lane's path which is nearest to the foremost living creep. While no creep of the team is alive in the lane, and in the first frame, it is the place where the team's creeps appear. Its z is always 1, not the height of the ground, and an unknown lane gives the position (0, 0, 1).

## Calls Which Need A Bot

A bot's script makes these calls itself, because they need the bot's player: `HoN.GetTeamBotBrain`, `IsDeniable`, `HasDeniablePotential`, `PurchaseRemaining`, `Sell`, `SellBySlot`, and `TeamShare` of a [unit](/docs/modding/bots/api/unit), and `LevelUp` of an [ability](/docs/modding/bots/api/ability). When a team brain makes one of them, nothing happens.
