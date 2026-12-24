---
sidebar_position: 8
id: ability
title: Ability
description: Bot Logic API Ability
slug: ./ability
---

# Ability

An ability belongs to a unit, and stands for the ability itself as well as for its state at the moment: its level, its cooldown, and its charges.

A script gets one with `unit:GetAbility(slot)`, which only answers for a unit of its own team. To use an ability, hand it to the call of the [bot brain](/docs/modding/bots/api/bot-brain#orders-to-abilities-and-items) which fits its target:

```lua
local ability = hero:GetAbility(0)
local position = enemy:GetPosition()
local behaviour = hero:GetBehavior()
local isCasting = behaviour ~= nil and behaviour:GetType() == 'Ability'

-- The First Ability Of Glacius Is Aimed At A Position
if ability ~= nil and position ~= nil and ability:CanActivate() and not isCasting then
    self:OrderAbilityPosition(ability, position)
end
```

The column "Answers" uses the words from the [Conventions](/docs/modding/bots/api/conventions#what-a-call-answers). A player cannot see how far an enemy has learned an ability, or whether it is on cooldown, so neither can a bot.

## Identity

<div align="center">
    | Call             | Answers | What It Returns |
    |:-----------------|:-------:|:----|
    | `IsValid()`      | always  | whether the ability is still there |
    | `GetTypeName()`  | always  | the name of the ability in the game's files, such as `Ability_Frosty1` |
    | `GetType()`      | always  | the number by which the match server knows this kind of ability |
    | `GetOwnerUnit()` | own     | the [unit](/docs/modding/bots/api/unit) which has the ability |
    | `GetSlot()`      | own     | the place of the ability, as `unit:GetAbility` numbers it |
</div>

## Learning

<div align="center">
    | Call            | Answers | What It Returns |
    |:----------------|:-------:|:----|
    | `GetLevel()`    | own     | the level which the unit has learned; 0 for an ability which it has not learned yet |
    | `GetMaxLevel()` | own     | the highest level of the ability |
    | `CanLevelUp()`  | own     | whether the unit can learn a level at the moment, because it has a point left and its own level is high enough |
</div>

<div align="center">
    | Call        | Answers | What It Does |
    |:------------|:-------:|:----|
    | `LevelUp()` | order   | learns a level, for the bot's own units only |
</div>

## Readiness

<div align="center">
    | Call              | Answers | What It Returns |
    |:------------------|:-------:|:----|
    | `CanActivate()`   | own     | whether the unit can use the ability at the moment: it has learned it, it is alive and neither stunned nor silenced, it has the mana, and the ability is not on cooldown; does not look at the charges, so ask `GetCharges()` as well; also `true` for a passive ability which the unit has learned |
    | `IsReady()`       | own     | whether the ability is not on cooldown; also `false` while a creature which it summoned stands in the way of another one |
    | `IsActive()`      | own     | whether the unit has learned the ability |
    | `IsDisabled()`    | own     | whether the unit is silenced, or the ability is switched off by its definition; always `false` for a silenced unit's passive abilities |
    | `IsAutoCasting()` | own     | whether the ability is switched on, both for one which the unit uses by itself and for any other one with a switch |
</div>

## Cost And Charges

<div align="center">
    | Call                     | Answers | What It Returns |
    |:-------------------------|:-------:|:----|
    | `GetManaCost()`          | own     | the mana which it costs to use, without the reductions of the unit |
    | `GetToggleOffManaCost()` | own     | the mana which it costs to switch it off |
    | `GetActiveManaCost()`    | own     | the mana which it takes while it is switched on |
    | `GetTriggeredManaCost()` | own     | the mana which each effect takes that it triggers |
    | `GetCharges()`           | own     | how many charges it has left |
    | `GetChargeCost()`        | own     | how many charges one use takes |
    | `GetInitialCharges()`    | own     | how many charges it starts with |
    | `GetMaxCharges()`        | own     | the highest number of charges; -1 for no limit |
</div>

## Cooldown

All times are in milliseconds.

<div align="center">
    | Call                                  | Answers | What It Returns |
    |:--------------------------------------|:-------:|:----|
    | `GetActualRemainingCooldownTime()`    | own     | how long the cooldown still lasts; 0 when there is none |
    | `GetActualRemainingCooldownPercent()` | own     | how much of the cooldown is left, as a share from 0 to 1 |
    | `GetCooldownTime()`                   | own     | how long the cooldown after a use lasts, without the reductions of the unit |
    | `GetToggleOffCooldownTime()`          | own     | how long the cooldown after switching it off lasts, without the reductions of the unit |
    | `GetCooldownOnDamage()`               | own     | how long the cooldown lasts which begins when the unit takes damage, without the reductions of the unit; 0 if damage starts none |
</div>

## Casting And Channelling

All times are in milliseconds.

<div align="center">
    | Call                        | Answers | What It Returns |
    |:----------------------------|:-------:|:----|
    | `GetAdjustedCastTime()`     | own     | how long the whole cast takes at the unit's present cast speed |
    | `GetAdjustedActionTime()`   | own     | the time from the start of the cast to the effect at the unit's present cast speed |
    | `GetCastTime()`             | own     | how long the whole cast takes without a change of the cast speed |
    | `GetCastActionTime()`       | own     | the time from the start of the cast to the effect without a change of the cast speed |
    | `GetChannelTime()`          | own     | how long it is channelled |
    | `GetActiveChannelTime()`    | own     | how much longer the present channelling lasts; 0 when there is none, and 4294967295 for one without an end |
    | `GetActiveChannelPercent()` | own     | how much of this channelling is done, as a share from 0 to 1; 0 when there is none |
    | `GetIsChanneling()`         | own     | whether it is one which is channelled at all, and not whether that happens at the moment |
</div>

## Range And Area

All distances are in game units. The ranges include the unit's bonus to its cast range, apart from `GetMinRange`, `GetRangeBuffer`, and `GetTargetRadius`.

<div align="center">
    | Call                                 | Answers | What It Returns |
    |:-------------------------------------|:-------:|:----|
    | `GetRange()`                         | own     | how far away the target can be, to which the size of the units is added, as for [an attack](/docs/modding/bots/api/unit#the-reach-of-an-attack) |
    | `GetMinRange()`                      | own     | how far away the target has to be at least |
    | `GetRangeBuffer()`                   | own     | how much further away the target can be by the time of the effect |
    | `GetForceRange()`                    | own     | the distance at which the effect always comes, in the direction of the target; 0 if it comes at the target |
    | `GetTargetRadius()`                  | own     | the radius of the area which the effect covers |
    | `GetChannelRange()`                  | own     | how far the target can go away before the channelling ends; 0 for no limit |
    | `GetLineCastRange()`                 | own     | the length of the line which the game client draws for it |
    | `GetLineCastMaxRange()`              | own     | the greatest length of this line |
    | `GetLineCastWidth()`                 | own     | the width of this line |
    | `GetAreaCastRange()`                 | own     | the radius of the area around the unit which the game client draws for it |
    | `GetConeCastRange()`                 | own     | the length of the cone which the game client draws for it |
    | `GetConeCastWidth()`                 | own     | the width of this cone |
    | `GetForceMaxRange()`                 | own     | whether the effect always comes at the full range, in the direction of the target |
    | `GetUsePathForRange()`               | own     | whether the range counts along the way to the target, and not in a straight line |
    | `GetAllowOutOfRangeCast()`           | own     | whether it can be used on a target out of range without going there first; the effect then comes at the end of the range |
    | `GetNoRangeClamp()`                  | own     | whether the effect comes at the target itself in this case |
    | `GetAllowOutOfRangeCastOnPosition()` | own     | whether it can be used on a position out of range without going there first, with its effect at that position |
    | `GetAllowOutOfBoundsCast()`          | own     | whether it can be used on a position outside the map |
    | `GetNeedVision()`                    | own     | whether the team has to see the position at which it is used |
</div>

## How It Is Used

<div align="center">
    | Call                                      | Answers | What It Returns |
    |:------------------------------------------|:-------:|:----|
    | `GetNoTurnToTarget()`                     | own     | whether the unit does not have to turn to the target |
    | `GetFrontQueue()`                         | own     | whether an order to use it goes before the orders which the unit already has |
    | `GetNonInterrupting()`                    | own     | whether using it does not interrupt what the unit is doing |
    | `GetDoubleActivate()`                     | own     | whether pressing its key twice uses it on the unit itself |
    | `GetAllowAutoCast()`                      | own     | whether a right-click on its icon has the unit use it by itself |
    | `GetIgnoreInvulnerable()`                 | own     | whether it also works on invulnerable targets |
    | `GetNoTargetIgnoreInvulnerable()`         | own     | whether it also works on invulnerable units around it when it needs no target |
    | `GetNoStun()`                             | own     | whether it can be used while the unit is stunned |
    | `GetIgnoreCooldown()`                     | own     | whether it can be used while it is on cooldown |
    | `GetIgnorePets()`                         | own     | whether it can be used again while the creatures which it summoned are alive |
    | `GetDeferChannelCost()`                   | own     | whether the mana and the cooldown are only due at the end of the channelling |
    | `GetDeferChannelImpact()`                 | own     | whether the effect only comes at the end of the channelling |
    | `GetAutoToggleOffWhenDisabled()`          | own     | whether it switches itself off when it can no longer be used |
    | `GetAutoToggleOffWithTriggeredManaCost()` | own     | whether it switches itself off when the mana does not reach for the next effect |
</div>

## Modifiers

Items and states can change an ability in ways which its definition lists under names, the modifier keys.

<div align="center">
    | Call                     | Answers | What It Returns |
    |:-------------------------|:-------:|:----|
    | `HasModifierKey(name)`   | own     | whether the ability has this modifier at the moment; `false` for one which only depends on a `condition` |
    | `GetActiveModifierKey()` | own     | the name of the modifier which the game has set on the ability itself; an empty text for none, also while a state of the unit changes the ability, so ask `HasModifierKey` |
</div>

## Before It Is Learned

Most properties depend on the level: the cost, the ranges, the times, and nearly all the calls which answer with `true` or `false`. For an ability which the unit has not learned, they return 0 or `false`, and not the value of the first level.
