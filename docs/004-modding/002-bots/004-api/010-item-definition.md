---
sidebar_position: 10
id: item-definition
title: Item Definition
description: Bot Logic API Item Definition
slug: ./item-definition
---

# Item Definition

An item definition says what a kind of item is: its price, its parts, and its properties. It is there whether or not anybody has such an item, so a bot uses it to decide what to buy.

A script gets one by the item's name in the game's files, from an item, or from another definition:

```lua
local stone = HoN.GetItemDefinition('Item_HomecomingStone')

-- Keeps One Stone At Hand, And Buys The Next One When It Is Used
if #hero:FindItemInInventory('Item_HomecomingStone') == 0 and self:GetGold() >= hero:GetItemCostRemaining(stone) then
    hero:PurchaseRemaining(stone)
end
```

A player can look all of this up in the shop, so every call here answers "always", in the words of the [Conventions](/docs/modding/bots/api/conventions#what-a-call-answers).

## Identity

<div align="center">
    | Call               | Answers | What It Returns |
    |:-------------------|:-------:|:----|
    | `IsValid()`        | always  | whether the definition is there |
    | `GetName()`        | always  | the name of the item in the game's files, such as `Item_Marchers` |
    | `GetDisplayName()` | always  | an empty text on a match server, which does not load the names that players see; use `GetName()` |
    | `GetTypeID()`      | always  | the number by which the match server knows this kind of item, the one which `item:GetType()` returns |
    | `GetMaxLevel()`    | always  | the highest level of the item, for one which can be upgraded |
    | `GetNew()`         | always  | whether the shop marks the item as a new one |
</div>

## Price And Shop

<div align="center">
    | Call                        | Answers | What It Returns |
    |:----------------------------|:-------:|:----|
    | `GetCost()`                 | always  | the gold which this item costs without its parts, which is the price of the recipe for one which has parts |
    | `GetTotalCost([variation])` | always  | the gold which the item costs with all its parts; `variation` picks one of the ways to put it together, counted from 0, which is the default |
    | `GetComponents()`           | always  | a list with the definitions of its parts, for the first way to put it together, and with the definition itself at the end, for the recipe, unless its parts turn into it without one |
    | `GetMaxOwned()`             | always  | how many of it a player can have at most; 0 for no limit |
    | `GetInitialStock()`         | always  | how many of it the shop has at the start |
    | `GetMaxStock()`             | always  | how many of it the shop can have at most |
    | `GetInitialStockDelay()`    | always  | the time until the shop has the first ones, in milliseconds |
    | `GetRestockDelay()`         | always  | the time until the shop gets another one, in milliseconds |
    | `GetNoPurchase()`           | always  | whether it cannot be bought |
    | `GetNoSell()`               | always  | whether it cannot be sold |
    | `GetNoStash()`              | always  | whether it cannot be put into the stash |
    | `GetNoDrop()`               | always  | whether it cannot be dropped |
</div>

## What Happens To It

<div align="center">
    | Call                           | Answers | What It Returns |
    |:-------------------------------|:-------:|:----|
    | `GetDropOnDeath()`             | always  | whether it falls to the ground when the unit dies |
    | `GetDropOnDeathFromOpponent()` | always  | whether it falls to the ground when an opponent kills the unit |
    | `GetBindOnPickup()`            | always  | whether it belongs to the first player who picks it up |
    | `GetAllowSharing()`            | always  | whether another player than its buyer can use it |
    | `GetAllowTransfer()`           | always  | whether a unit which does not own it can hand it to another one |
    | `GetAllowDisassemble()`        | always  | whether it can be taken apart into its parts |
    | `GetAutoAssemble()`            | always  | whether its parts turn into it without a recipe |
    | `GetDestroyOnEmpty()`          | always  | whether it disappears with its last charge |
    | `GetRechargeable()`            | always  | whether another one of the same kind adds its charges to it |
    | `GetAutoRecharge()`            | always  | the value of the `autorecharge` attribute in its definition, which nothing in the game uses |
    | `GetUndestroyable()`           | always  | whether it cannot be destroyed while it lies on the ground |
</div>

## Its Charges And Its Use

<div align="center">
    | Call                  | Answers | What It Returns |
    |:----------------------|:-------:|:----|
    | `GetInitialCharges()` | always  | how many charges it starts with |
    | `GetIsChanneling()`   | always  | whether it is one which is channelled at all, and not whether that happens at the moment |
    | `GetSafeChannel()`    | always  | whether the game client keeps a player from breaking the channelling by accident; an order of a bot breaks it all the same |
    | `GetFrontQueue()`     | always  | whether an order to use it goes before the orders which the unit already has |
    | `GetNoPerplex()`      | always  | whether it can be used while the unit is perplexed |
</div>

## Properties Which Depend On The Level

These calls need the level as their argument, **counted from 0**, so that 0 is the first level. Without it, they log a warning and return nothing. Most items have only one level.

```lua
local range = HoN.GetItemDefinition('Item_HealthPotion'):GetRange(0)
```

Times are in milliseconds, and distances in game units, without the bonuses of a unit.

<div align="center">
    | Call                              | Answers | What It Returns |
    |:----------------------------------|:-------:|:----|
    | `GetManaCost(level)`              | always  | the mana which it costs to use, without the reductions of the unit |
    | `GetToggleOffManaCost(level)`     | always  | the mana which it costs to switch it off |
    | `GetActiveManaCost(level)`        | always  | the mana which it takes while it is switched on |
    | `GetTriggeredManaCost(level)`     | always  | the mana which each effect takes that it triggers |
    | `GetChargeCost(level)`            | always  | how many charges one use takes |
    | `GetCooldownTime(level)`          | always  | how long the cooldown after a use lasts |
    | `GetToggleOffCooldownTime(level)` | always  | how long the cooldown after switching it off lasts |
    | `GetCooldownOnDamage(level)`      | always  | how long the cooldown lasts which begins when the unit takes damage; 0 if damage starts none |
    | `GetCastTime(level)`              | always  | how long the whole cast takes |
    | `GetCastActionTime(level)`        | always  | the time from the start of the cast to the effect |
    | `GetChannelTime(level)`           | always  | how long it is channelled |
    | `GetRange(level)`                 | always  | how far away the target can be |
    | `GetMinRange(level)`              | always  | how far away the target has to be at least |
    | `GetRangeBuffer(level)`           | always  | how much further away the target can be by the time of the effect |
    | `GetForceRange(level)`            | always  | the distance at which the effect always comes, in the direction of the target; 0 if it comes at the target |
    | `GetTargetRadius(level)`          | always  | the radius of the area which the effect covers |
    | `GetChannelRange(level)`          | always  | how far the target can go away before the channelling ends; 0 for no limit |
    | `GetLineCastRange(level)`         | always  | the length of the line which the game client draws for it |
    | `GetLineCastMaxRange(level)`      | always  | the greatest length of this line |
    | `GetLineCastWidth(level)`         | always  | the width of this line |
    | `GetAreaCastRange(level)`         | always  | the radius of the area around the unit which the game client draws for it |
    | `GetConeCastRange(level)`         | always  | the length of the cone which the game client draws for it |
    | `GetConeCastWidth(level)`         | always  | the width of this cone |
</div>

<div align="center">
    | Call                                           | Answers | What It Returns |
    |:-----------------------------------------------|:-------:|:----|
    | `GetForceMaxRange(level)`                      | always  | whether the effect always comes at the full range, in the direction of the target |
    | `GetUsePathForRange(level)`                    | always  | whether the range counts along the way to the target, and not in a straight line |
    | `GetAllowOutOfRangeCast(level)`                | always  | whether it can be used on a target out of range without going there first; the effect then comes at the end of the range |
    | `GetNoRangeClamp(level)`                       | always  | whether the effect comes at the target itself in this case |
    | `GetAllowOutOfRangeCastOnPosition(level)`      | always  | whether it can be used on a position out of range without going there first, with its effect at that position |
    | `GetAllowOutOfBoundsCast(level)`               | always  | whether it can be used on a position outside the map |
    | `GetNeedVision(level)`                         | always  | whether the team has to see the position at which it is used |
    | `GetNoTurnToTarget(level)`                     | always  | whether the unit does not have to turn to the target |
    | `GetNonInterrupting(level)`                    | always  | whether using it does not interrupt what the unit is doing |
    | `GetDoubleActivate(level)`                     | always  | whether pressing its key twice uses it on the unit itself |
    | `GetAllowAutoCast(level)`                      | always  | whether a right-click on its icon has the unit use it by itself |
    | `GetIgnoreInvulnerable(level)`                 | always  | whether it also works on invulnerable targets |
    | `GetNoTargetIgnoreInvulnerable(level)`         | always  | whether it also works on invulnerable units around it when it needs no target |
    | `GetNoStun(level)`                             | always  | whether it can be used while the unit is stunned |
    | `GetIgnoreCooldown(level)`                     | always  | whether it can be used while it is on cooldown |
    | `GetIgnorePets(level)`                         | always  | whether it can be used again while the creatures which it summoned are alive |
    | `GetDeferChannelCost(level)`                   | always  | whether the mana and the cooldown are only due at the end of the channelling |
    | `GetDeferChannelImpact(level)`                 | always  | whether the effect only comes at the end of the channelling |
    | `GetAutoToggleOffWhenDisabled(level)`          | always  | whether it switches itself off when it can no longer be used |
    | `GetAutoToggleOffWithTriggeredManaCost(level)` | always  | whether it switches itself off when the mana does not reach for the next effect |
    | `GetDisabled(level)`                           | always  | whether its definition switches it off |
    | `GetNoForce(level)`                            | always  | whether it can be used while an effect controls the unit |
</div>
