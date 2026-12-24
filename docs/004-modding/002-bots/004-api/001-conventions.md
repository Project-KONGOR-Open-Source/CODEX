---
sidebar_position: 1
id: conventions
title: Conventions
description: Bot Logic API Conventions
slug: ./conventions
---

# Conventions

The bot logic API is the set of functions and objects which the match server gives to a bot's script. This page explains what holds for all of them, and what the words in the tables of the other pages mean.

## The Objects

<div align="center">
    | Page                                                                            | What It Is                                               | Where A Script Gets One                                             | Type Name |
    |:-------------------------------------------------------------------------------:|:---------------------------------------------------------|:--------------------------------------------------------------------|:---:|
    | [HoN](/docs/modding/bots/api/hon)                                               | the match, the map, and the clocks                       | it is a global library                                              |  |
    | [Bot Brain](/docs/modding/bots/api/bot-brain)                                   | the bot itself, which gives the orders                   | `object` in the bot's script                                        | `CBotBrain` |
    | [Team Brain](/docs/modding/bots/api/team-brain)                                 | what the bots of a team share                            | `object` in the team's script, `HoN.GetTeamBotBrain()`              | `CTeamBotBrain` |
    | [Unit](/docs/modding/bots/api/unit)                                             | a hero, a creep, a building, or anything else on the map | `object:GetHeroUnit()`, `HoN.GetUnitsInRadius()`, `HoN.GetHeroes()` | `IUnitEntity` |
    | [Behaviour](/docs/modding/bots/api/behaviour-and-action-state)                  | the order which a unit is carrying out                   | `unit:GetBehavior()`                                                | `IBehavior` |
    | [Action State](/docs/modding/bots/api/behaviour-and-action-state#action-states) | the attack, the cast, or the movement of a unit          | from a behaviour                                                    | `IActionState` |
    | [Player](/docs/modding/bots/api/behaviour-and-action-state#players)             | the player who gave an order                             | `behaviour:GetIssuedPlayer()`                                       | `CPlayer` |
    | [Ability](/docs/modding/bots/api/ability)                                       | an ability of a unit                                     | `unit:GetAbility()`                                                 | `IEntityAbility` |
    | [Item](/docs/modding/bots/api/item)                                             | an item which a unit carries, or which is in its stash   | `unit:GetItem()`, `unit:GetInventory()`                             | `IEntityItem` |
    | [Item Definition](/docs/modding/bots/api/item-definition)                       | what a kind of item is, whether or not anybody has one   | `HoN.GetItemDefinition()`, `item:GetItemDefinition()`               | `CItemDefinition` |
    | [Vector3](/docs/modding/bots/api/vector3)                                       | a position or a direction                                | `Vector3.Create()`, `unit:GetPosition()`                            | `Vector3` |
    | [Node And Link](/docs/modding/bots/api/bot-meta-data#nodes-and-links)           | a place in the map data, and the way between two places  | from the `BotMetaData` library                                      | `CBotMetaDataNode`, `CBotMetaDataLink` |
</div>

The functions of a library are called with a dot, as in `HoN.GetGameTime()`. The functions of an object are called with a colon, as in `hero:GetHealth()`. The tables show the functions of an object without the object, as `GetHealth()`. An argument in square brackets can be left out.

The type name is what `HoN.GetMetatable` takes.

## What A Call Answers

A call gives a bot only what a player on its team could see or look up. The column "Answers" says for each call which part of this rule applies to it:

<div align="center">
    | Word       | About Its Own Team                                          | About Anybody Else |
    |:----------:|:------------------------------------------------------------|:----|
    | always     | an answer                                                   | an answer, seen or not, since it is fixed or public |
    | scoreboard | an answer                                                   | an answer about every hero, seen or not, since the scoreboard shows it to everybody; about any other unit only while the bot's team sees it |
    | seen       | an answer                                                   | an answer only while the bot's team sees the unit |
    | own        | an answer                                                   | never an answer |
    | order      | nothing, since the call gives an order or changes something | nothing |
</div>

A team sees a unit when the unit is in the sight of any of its units or buildings, and is not invisible to them.

**Some calls are about a place and not about a unit,** such as `HoN.GetProjectiles`. When such a call is "seen", its answer holds only what the bot's team sees there, or what the map on its players' screens shows there.

**A unit can change its form.** Some abilities change for a while what is otherwise fixed about a hero, such as its attack type or its primary attribute. The calls which are "always" show such a change only while the bot's team sees the unit. Out of sight, they answer with what the hero is by itself, under the game mode and the options of the match.

**An illusion looks like its hero.** To the other team, it answers the calls which are "always" as its hero does, apart from its [unique ID](/docs/modding/bots/api/unit#identity). While it is in sight, its final attack damage, its speed, and its access to the stash are also given as those of its hero, although the true values of an illusion can be lower. Its own team gets the true values.

**Buildings are the exception.** The map shows every building to everybody, so some calls answer about a building out of sight as well. The tables add "buildings always" for these.

A call which refuses to answer returns nothing, which a script reads as `nil`. An enemy can walk into the fog of war between two frames, so check every answer about an enemy before you use it:

```lua
local health = enemy:GetHealth()

if health ~= nil and health < 200 then
    self.target = enemy
end
```

Save the answer in a variable first, as the example does. `tostring(enemy:GetHealth())` raises an error when the call returns nothing, because `tostring` then gets no argument at all.

With the setting `sv_botDebugVision` on, most calls log a warning when they refuse.

## Units Of Measurement

- **Distances, ranges, and radii** are in game units, the unit of the map's coordinates. The x and y axes lie on the ground, and z is the height.
- **Times** are in milliseconds, with a few exceptions, which their pages name.
- **Speeds** are in game units per second.
- **Shares** such as health in per cent, evasion, and life steal go from 0 to 1, where 1 is all of it. The names of some of these calls end in `Percent` all the same.
- **Teams** are numbers. Compare them with `HoN.GetLegionTeam()`, `HoN.GetHellbourneTeam()`, and `HoN.GetNeutralTeam()`.
- **Names** of heroes, items, and states are the names in the game's files, such as `Hero_Frosty` and `Item_Marchers`, and not the ones which players see.

## Objects That Are Gone

A unit which was taken off the map can still be in a script's table. Units, abilities, items, item definitions, behaviours, and players have `IsValid()`, which says whether the object is still there. A call on `nil` raises an error, so check for that first:

```lua
local target = self.target

if target ~= nil and (not target:IsValid() or not target:IsAlive()) then
    self.target = nil
end
```

Any other call on a unit, an ability, an item, or an item definition which is gone logs a warning and returns nothing. A call on a behaviour or an action state which is gone raises an error.

The same unit is always the same object, so two variables can be compared with `==`, and a unit can be the key of a table.

## Tables Keyed By Unique ID

Most calls which return several units return a table with the units' unique IDs as its keys. Walk through such a table with `pairs`. Neither `ipairs` nor `#` works on it:

```lua
for uniqueID, unit in pairs(HoN.GetHeroes(HoN.GetLegionTeam())) do
    Echo(unit:GetTypeName())
end
```

Where a page says that a call returns a list, walk through it with `ipairs`. Other tables have named fields, or gaps, as their pages say.

```lua
for _, state in ipairs(hero:GetStates()) do
    Echo(state.name)
end
```

## Wrong Arguments

A missing argument, or a table where a number belongs, raises an error, which ends the callback. The `Order` calls of the [bot brain](/docs/modding/bots/api/bot-brain#orders) are an exception for a missing ability, item, or target unit: they do nothing, and all of them but `OrderEntity` log a warning. A name which does not exist, such as that of an unknown item, only logs a warning, and the call returns nothing. The setting `lua_warningsAsErrors` turns these warnings into errors.

An object of the wrong kind, such as an ability in the place of a unit, raises an error as well. This is also true for an argument which can be left out, and for `IsValid()`. An argument which can be left out can also be `nil`.
