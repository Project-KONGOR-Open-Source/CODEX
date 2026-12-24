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

The team brain's `onthink` runs before those of its bots, and gets the first four fields only. Its `nDifficulty` is the highest level among the bots of its team.

## oncombatevent

The match server calls `oncombatevent` for each event in the combat log of the bot's hero, right before `onthink`, and only while the bot has a hero. The combat log holds what the hero did, and what was done to it. An event which no entry of the hero's own combat log describes, such as a fight between two other heroes, never arrives here.

Equal events which follow each other closely arrive as one. `Times` then says how many there were, and the damage and the healing are added up.

### The Fields Of Every Event

The argument is a table. A field which has no value is `nil`.

<div align="center">
    | Field                                       | Type   | Meaning |
    |:-------------------------------------------:|:------:|:----|
    | `Type`                                      | text   | the kind of event, from the table below |
    | `Times`                                     | number | how many equal events this one stands for |
    | `TimeStamp`                                 | number | when the first of them happened, in milliseconds, on the clock of `HoN.GetGameTime()` |
    | `SourceUnit`                                | unit   | the unit which caused the event |
    | `TargetUnit`                                | unit   | the unit to which it happened |
    | `InflictorUnit`                             | unit   | the unit through which it happened; `nil` for an ability or an item, whose name is in `InflictorName` |
    | `SourceName`, `TargetName`, `InflictorName` | text   | the names of the same three in the game's files, such as `Hero_Frosty` |
    | `SourcePlayerName`, `TargetPlayerName`      | text   | the names of the players who own the source and the target |
    | `SourcePlayerColor`, `TargetPlayerColor`    | text   | the names of these players' colours |
</div>

:::note
    An event names its source even when the bot's team cannot see it, as the combat log of a player does. The calls about that unit still answer only what their pages say.
:::

### The Kinds Of Events

<div align="center">
    | `Type`                     | When It Happens                                                                                                | Additional Fields |
    |:--------------------------:|:---------------------------------------------------------------------------------------------------------------|:----|
    | `Damage`                   | the hero took damage                                                                                           | damage |
    | `Attack`                   | the hero damaged something                                                                                     | damage |
    | `Heal`                     | the hero was healed                                                                                            | `Healed` |
    | `Set_Health`               | an effect changed the hero's health directly, without the bonuses which change healing                         | `Healed` |
    | `Buff`, `Debuff`           | a buff or a debuff was put on the hero                                                                         | state |
    | `State`                    | another state was put on the hero                                                                              | state |
    | `Buff_Swap`                | a state of any kind was replaced by another one                                                                | state |
    | `Debuff_End`               | a **buff** of the hero ended                                                                                   | `StateName`, `StateLevel` |
    | `Buff_End`                 | a **debuff** of the hero ended                                                                                 | `StateName`, `StateLevel` |
    | `State_End`                | another state of the hero ended                                                                                | `StateName`, `StateLevel` |
    | `Purge`, `Dispel`, `Other` | a buff, a debuff, or another state was removed from the hero by an effect; `InflictorName` is the state's name | none |
    | `Ability`, `Item`          | the hero used an ability, or an item                                                                           | `EffectType` |
    | `Projectile_Target`        | a projectile was launched at the hero                                                                          | projectile |
    | `Kill`                     | the hero killed a hero                                                                                         | none |
    | `Killed`                   | the hero was killed                                                                                            | none |
    | `Death`, `Respawn`         | the hero died, or came back to life                                                                            | none |
</div>

:::warning
    `Buff_End` and `Debuff_End` have each other's meaning, as the table says. Go by `StateName` instead, which is right in both.
:::

A state's event has no `SourceUnit` when the state begins. The unit which put it there is `InflictorUnit`, if a unit did.

### The Additional Fields

<div align="center">
    | Field                    | Type    | Meaning |
    |:------------------------:|:-------:|:----|
    | `DamageApplied`          | number  | the damage which the target took, after its armour and everything else which reduces damage |
    | `DamageAttempted`        | number  | the damage before that |
    | `DamageType`             | text    | the types of the damage, as the game mechanics file names them, with spaces between them; empty when there is none |
    | `DamageSuperType`        | text    | `Attack`, `Spell`, or `Invalid` for neither |
    | `Healed`                 | number  | the health which the hero got; negative when an effect took health away |
    | `EffectType`             | text    | the types of the effect, in the same form as `DamageType` |
    | `StateName`              | text    | the name of the state in the game's files |
    | `StateLevel`             | number  | the level of the state |
    | `StateDuration`          | number  | how long the state lasts, in milliseconds |
    | `ProjectileID`           | number  | the entity index of the projectile, for [`HoN.GameEntityExists`](/docs/modding/bots/api/hon#units-and-heroes); it is not a unique ID |
    | `ProjectileLifetime`     | number  | how long the projectile lives, in milliseconds |
    | `ProjectileDisjointable` | boolean | whether the projectile loses a target which vanishes or moves away in an instant |
</div>

A bot which remembers who attacked it last needs only a few lines:

```lua
function object:oncombatevent(event)
    if event.Type == 'Damage' and event.SourceUnit ~= nil then
        self.lastAttacker = event.SourceUnit
        self.lastAttackTime = event.TimeStamp
    end
end
```
