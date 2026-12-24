---
sidebar_position: 2
id: callbacks-and-events
title: Callbacks And Events
description: Bot Logic API Callbacks And Events
slug: ./callbacks-and-events
---

# Callbacks And Events

A callback is a function which the script puts into its `object`, and which the match server calls. A bot brain has two, `onthink` and `oncombatevent`, and a team brain has only `onthink`. The match server ignores what a callback returns.

```lua
local object = getfenv(0).object

function object:onthink(variables)
end

function object:oncombatevent(event)
end
```

An error in a callback is logged with its file and line, and ends that call only. A callback which the script does not define is left out without a message.

The match server calls no other function of a script. Some scripts define an `onpickframe` as well, but it is never called.

## onthink

The match server calls `onthink` in every frame while the heroes are on the map: before the first creeps, during the match, and after it has been decided. It does not call it during hero selection or while the match is paused. With `sv_botFrameDistribution` above 1, each bot has its turn only once in that many frames. Dead heroes think too, so check whether the hero is alive.

The argument is a table:

<div align="center">
    | Field                  | Type    | Meaning |
    |:----------------------:|:-------:|:----|
    | `nDifficulty`          | number  | the bot's level from 1 to 5: its own, or the level of the match for a bot without one |
    | `sMapName`             | text    | the name of the map, such as `caldavar` |
    | `bIsPractice`          | boolean | whether the match is a practice match |
    | `bIsRetail`            | boolean | always `true` in a released match server |
    | `bAIUnitControlActive` | boolean | whether the helper script which controls the additional units of a human player is on; it means nothing to a bot |
</div>

The team brain's `onthink` runs before those of its bots, and gets only `nDifficulty`, `sMapName`, and `bIsPractice`. Its `nDifficulty` is the highest level among the bots of its team.

## oncombatevent

The match server calls `oncombatevent` for each event in the combat log of the bot's hero, right before `onthink`, and only while the bot has a hero. The combat log holds what the hero did, and what was done to it. A fight between two other heroes is not in it, so the bot gets no event about such a fight.

### When An Event Arrives

A bot thinks before the units act, so it gets the event of a hit one frame after the hit. In that same frame, `GetHealth()` gives the health which the hero has left after the hit.

The setting `sv_botEventInterval` lets a match server hold the events back. It is the shortest time from one delivery of events to the next, in milliseconds:

- At `0`, a bot gets its events each time it thinks, and every event arrives by itself.
- Above `0`, a bot gets the events of the whole interval together. Events of the same type with the same source, target, and inflictor are merged into one. `Times` says how many there were, and the damage and the healing are added up. When the states or the types of the damage differ, only the first one is named.
- Below `0`, a bot gets no events at all.

### What An Event Leaves Out

An event tells a bot what its hero's player could know, and not more:

- **An event names only units which the bot's team sees** at the moment when the bot gets the event. When the team does not see the source, or the source is gone by then, all fields whose names begin with `Source` are `nil`. The fields about the inflictor are then `nil` too, unless the inflictor is a unit which the team sees. The same is true for the target and its fields. A unit which attacks out of the fog of war becomes visible for a moment, but only after its first hit. The event of that first hit therefore has no source, and the events of the following hits usually have one.
- **`Kill`, `Killed`, and `Death` give the names in any case,** because every player is told who killed a hero.
- **Some events do not arrive at all:** a hit of the bot's hero on a unit which the team does not see, the kill of an illusion which it does not see, a projectile which such a unit launches at the hero, and a state which [`HasState`](/docs/modding/bots/api/unit#states) would not tell about.

Some states are hidden, which means that the game does not show them on the hero. A bot can get the start of such a state without its end. This happens when a creep or a gadget of its own team put the state on the hero and is gone when the state ends, or when an enemy renewed the state in the meantime. To find out whether the hero still has a state, ask `HasState`, and do not wait for the event of its end.

### The Fields Of Every Event

The argument is a table. A field which has no value is `nil`.

<div align="center">
    | Field                                       | Type   | Meaning |
    |:-------------------------------------------:|:------:|:----|
    | `Type`                                      | text   | the kind of event, from the table below |
    | `Times`                                     | number | how many events were merged into this one; always 1 unless `sv_botEventInterval` is above 0 |
    | `TimeStamp`                                 | number | when the first of them happened, in milliseconds, on the clock of `HoN.GetGameTime()` |
    | `SourceUnit`                                | unit   | the unit which caused the event |
    | `TargetUnit`                                | unit   | the unit to which it happened |
    | `InflictorUnit`                             | unit   | the unit through which it happened; `nil` for an ability or an item, whose name is in `InflictorName` |
    | `SourceName`, `TargetName`, `InflictorName` | text   | the names of the same three in the game's files, such as `Hero_Frosty` |
    | `SourcePlayerName`, `TargetPlayerName`      | text   | the names of the players who own the source and the target |
    | `SourcePlayerColor`, `TargetPlayerColor`    | text   | the names of these players' colours |
</div>

### The Kinds Of Events

In the last column, "damage" stands for the four fields whose names begin with `Damage`, "state" for the three which begin with `State`, and "projectile" for the three which begin with `Projectile`. [The Additional Fields](#the-additional-fields) describes them all.

<div align="center">
    | `Type`                     | When It Happens                                                                                                                                                 | Additional Fields |
    |:--------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------|:----|
    | `Damage`                   | the hero took damage                                                                                                                                            | damage |
    | `Attack`                   | the hero damaged something                                                                                                                                      | damage |
    | `Heal`                     | the hero was healed; there is no `InflictorName` when an ability or an item did it                                                                              | `Healed` |
    | `Set_Health`               | an effect changed the hero's health directly, without the bonuses which change healing                                                                          | `Healed` |
    | `Buff`, `Debuff`           | a buff or a debuff was put on the hero; there is no event when one is only renewed                                                                              | state |
    | `State`                    | another state was put on the hero                                                                                                                               | state |
    | `Buff_Swap`                | a state of any kind was copied or moved to the hero from another unit                                                                                           | state |
    | `Buff_End`, `Debuff_End`   | a buff or a debuff of the hero ended                                                                                                                            | `StateName`, `StateLevel` |
    | `State_End`                | another state of the hero ended                                                                                                                                 | `StateName`, `StateLevel` |
    | `Purge`, `Dispel`, `Other` | a buff, a debuff, or another state was removed from the hero by an effect; `InflictorName` is the state's name, and `nil` when the team does not see the source | none |
    | `Ability`, `Item`          | the hero used an ability, or an item                                                                                                                            | `EffectType` |
    | `Projectile_Target`        | a projectile was launched at the hero                                                                                                                           | projectile |
    | `Kill`                     | the hero killed a hero                                                                                                                                          | none |
    | `Killed`                   | the hero was killed                                                                                                                                             | none |
    | `Death`, `Respawn`         | the hero died, or came back to life                                                                                                                             | none |
</div>

A state's event has no `SourceUnit` when the state begins. The unit which put it there is `InflictorUnit`, if a unit did.

### The Additional Fields

<div align="center">
    | Field                    | Type    | Meaning |
    |:------------------------:|:-------:|:----|
    | `DamageApplied`          | number  | the damage of the hit after the target's armour, but before the states of a hero change it, as the screen after a hero's death shows it |
    | `DamageAttempted`        | number  | the damage before the armour |
    | `DamageType`             | text    | the types of the damage, as the game mechanics file names them, with spaces between them; empty when there is none |
    | `DamageSuperType`        | text    | `Attack`, `Spell`, or `Invalid` for neither |
    | `Healed`                 | number  | the amount of the healing, even if the hero needed less of it to reach its full health; negative when an effect took health away |
    | `EffectType`             | text    | the types of the effect, in the same form as `DamageType` |
    | `StateName`              | text    | the name of the state in the game's files |
    | `StateLevel`             | number  | the level of the state |
    | `StateDuration`          | number  | how long the state lasts, in milliseconds |
    | `ProjectileID`           | number  | the entity index of the projectile, for [`HoN.GameEntityExists`](/docs/modding/bots/api/hon#units-and-heroes); it is not a unique ID |
    | `ProjectileLifetime`     | number  | how long the projectile lives, in milliseconds |
    | `ProjectileDisjointable` | boolean | whether the projectile loses a target which vanishes or moves away in an instant |
</div>

A hero can lose less or more health than `DamageApplied` says, for example when one of its states absorbs a part of the hit, or makes the hit stronger. To learn how much it really lost, compare its health with that of the frame before.

A bot which remembers who attacked it last needs only a few lines:

```lua
function object:oncombatevent(event)
    if event.Type == 'Damage' and event.SourceUnit ~= nil then
        self.lastAttacker = event.SourceUnit
        self.lastAttackTime = event.TimeStamp
    end
end
```
