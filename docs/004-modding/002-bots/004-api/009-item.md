---
sidebar_position: 9
id: item
title: Item
description: Bot Logic API Item
slug: ./item
---

# Item

An item is a thing which a unit carries, or which lies in its stash. What a kind of item is, whether or not anybody has one, is in its [item definition](/docs/modding/bots/api/item-definition).

A script gets an item with `unit:GetItem(slot)`, `unit:GetInventory()`, or `unit:FindItemInInventory(name)`. To use one, hand it to the call of the [bot brain](/docs/modding/bots/api/bot-brain#orders-to-abilities-and-items) which fits its target:

```lua
if hero:GetHealthPercent() < 0.5 then
    for slot, item in pairs(hero:GetInventory()) do
        if item:GetTypeName() == 'Item_HealthPotion' and item:CanActivate() then
            self:OrderItemEntity(item, hero)
            break
        end
    end
end
```

The column "Answers" uses the words from the [Conventions](/docs/modding/bots/api/conventions#what-a-call-answers). For an item, "seen" means that the bot's team sees the unit which carries it. An item in an enemy's stash never counts as seen.

## Identity

<div align="center">
    | Call                        | Answers | What It Returns |
    |:----------------------------|:-------:|:----|
    | `IsValid()`                 | always  | whether the item is still there |
    | `GetTypeName()`             | always  | the name of the item in the game's files, such as `Item_Marchers` |
    | `GetType()`                 | always  | the number by which the match server knows this kind of item |
    | `GetItemDefinition()`       | always  | the [definition](/docs/modding/bots/api/item-definition) of this kind of item |
    | `GetCategory()`             | seen    | the category of the item in its definition, as a text |
    | `GetOwnerUnit()`            | seen    | the [unit](/docs/modding/bots/api/unit) which carries the item |
    | `GetPurchaserPlayersHero()` | seen    | the hero of the player who bought the item; for an item without a buyer nothing, with a warning |
    | `GetSlot()`                 | seen    | the place of the item: 1 to 6 in the backpack, as `unit:GetItem` numbers it; anywhere else a higher number which `unit:GetItem` does not understand |
    | `IsRecipe()`                | seen    | whether the item has parts and is not put together yet, so that it is only its own recipe |
    | `GetComponents()`           | seen    | a list with the definitions of its parts, and with its own definition at the end, for the recipe, unless its parts turn into it without one; an empty list when the call refuses to answer |
</div>

## Readiness

<div align="center">
    | Call              | Answers | What It Returns |
    |:------------------|:-------:|:----|
    | `CanActivate()`   | own     | whether the unit can use the item at the moment: its player may use it, and the unit is alive, can use items, has the mana, and the item is not on cooldown; also `true` for a recipe or a part, and does not look at the charges |
    | `CanUse()`        | own     | whether the unit's player may use the item at all, because they bought it, because nobody did, or because it can be shared; `false` for an item which a courier has been sent for |
    | `CanDrop()`       | own     | whether the unit can put the item down; `false` only while the item is switched on |
    | `IsActive()`      | own     | whether the unit has the item in use, which means that it is one which this player may use |
    | `IsAutoCasting()` | own     | whether the item is switched on |
    | `GetLevel()`      | own     | the level of the item, for one which can be upgraded |
    | `GetMaxLevel()`   | seen    | the highest level of the item |
    | `GetDisabled()`   | seen    | whether its definition switches it off |
</div>

## Cost And Charges

<div align="center">
    | Call                     | Answers | What It Returns |
    |:-------------------------|:-------:|:----|
    | `GetManaCost()`          | seen    | the mana which it costs to use, without the reductions of the unit |
    | `GetToggleOffManaCost()` | seen    | the mana which it costs to switch it off |
    | `GetActiveManaCost()`    | seen    | the mana which it takes while it is switched on |
    | `GetTriggeredManaCost()` | seen    | the mana which each effect takes that it triggers |
    | `GetCharges()`           | seen    | how many charges it has left; 0 for an item which is not put together |
    | `GetChargeCost()`        | seen    | how many charges one use takes |
    | `GetInitialCharges()`    | seen    | how many charges it starts with |
    | `GetMaxCharges()`        | seen    | the highest number of charges; -1 for no limit |
</div>

## Cooldown, Casting, And Channelling

All times are in milliseconds.

<div align="center">
    | Call                         | Answers | What It Returns |
    |:-----------------------------|:-------:|:----|
    | `GetRemainingCooldownTime()` | own     | how long the cooldown still lasts; 0 when there is none |
    | `GetCooldownTime()`          | seen    | how long the cooldown after a use lasts, without the reductions of the unit |
    | `GetToggleOffCooldownTime()` | seen    | how long the cooldown after switching it off lasts, without the reductions of the unit |
    | `GetCooldownOnDamage()`      | seen    | how long the cooldown lasts which begins when the unit takes damage, without the reductions of the unit; 0 if damage starts none |
    | `GetCastTime()`              | seen    | how long the whole cast takes |
    | `GetCastActionTime()`        | seen    | the time from the start of the cast to the effect |
    | `GetChannelTime()`           | seen    | how long it is channelled |
    | `GetIsChanneling()`          | seen    | whether it is one which is channelled at all, and not whether that happens at the moment |
</div>

## Range And Area

All distances are in game units. The ranges include the unit's bonus to its cast range, apart from `GetMinRange`, `GetRangeBuffer`, and `GetTargetRadius`.

<div align="center">
    | Call                                 | Answers | What It Returns |
    |:-------------------------------------|:-------:|:----|
    | `GetRange()`                         | seen    | how far away the target can be, to which the size of the units is added, as for [an attack](/docs/modding/bots/api/unit#the-reach-of-an-attack) |
    | `GetMinRange()`                      | seen    | how far away the target has to be at least |
    | `GetRangeBuffer()`                   | seen    | how much further away the target can be by the time of the effect |
    | `GetForceRange()`                    | seen    | the distance at which the effect always comes, in the direction of the target; 0 if it comes at the target |
    | `GetTargetRadius()`                  | seen    | the radius of the area which the effect covers |
    | `GetChannelRange()`                  | seen    | how far the target can go away before the channelling ends; 0 for no limit |
    | `GetLineCastRange()`                 | seen    | the length of the line which the game client draws for it |
    | `GetLineCastMaxRange()`              | seen    | the greatest length of this line |
    | `GetLineCastWidth()`                 | seen    | the width of this line |
    | `GetAreaCastRange()`                 | seen    | the radius of the area around the unit which the game client draws for it |
    | `GetConeCastRange()`                 | seen    | the length of the cone which the game client draws for it |
    | `GetConeCastWidth()`                 | seen    | the width of this cone |
    | `GetForceMaxRange()`                 | seen    | whether the effect always comes at the full range, in the direction of the target |
    | `GetUsePathForRange()`               | seen    | whether the range counts along the way to the target, and not in a straight line |
    | `GetAllowOutOfRangeCast()`           | seen    | whether it can be used on a target out of range without going there first; the effect then comes at the end of the range |
    | `GetNoRangeClamp()`                  | seen    | whether the effect comes at the target itself in this case |
    | `GetAllowOutOfRangeCastOnPosition()` | seen    | whether it can be used on a position out of range without going there first, with its effect at that position |
    | `GetAllowOutOfBoundsCast()`          | seen    | whether it can be used on a position outside the map |
    | `GetNeedVision()`                    | seen    | whether the team has to see the position at which it is used |
</div>

## How It Is Used

<div align="center">
    | Call                                      | Answers | What It Returns |
    |:------------------------------------------|:-------:|:----|
    | `GetNoTurnToTarget()`                     | seen    | whether the unit does not have to turn to the target |
    | `GetFrontQueue()`                         | seen    | whether an order to use it goes before the orders which the unit already has |
    | `GetNonInterrupting()`                    | seen    | whether using it does not interrupt what the unit is doing |
    | `GetDoubleActivate()`                     | seen    | whether pressing its key twice uses it on the unit itself |
    | `GetAllowAutoCast()`                      | seen    | whether a right-click on its icon has the unit use it by itself |
    | `GetIgnoreInvulnerable()`                 | seen    | whether it also works on invulnerable targets |
    | `GetNoTargetIgnoreInvulnerable()`         | seen    | whether it also works on invulnerable units around it when it needs no target |
    | `GetNoStun()`                             | seen    | whether it can be used while the unit is stunned |
    | `GetIgnoreCooldown()`                     | seen    | whether it can be used while it is on cooldown |
    | `GetIgnorePets()`                         | seen    | whether it can be used again while the creatures which it summoned are alive |
    | `GetDeferChannelCost()`                   | seen    | whether the mana and the cooldown are only due at the end of the channelling |
    | `GetDeferChannelImpact()`                 | seen    | whether the effect only comes at the end of the channelling |
    | `GetAutoToggleOffWhenDisabled()`          | seen    | whether it switches itself off when it can no longer be used |
    | `GetAutoToggleOffWithTriggeredManaCost()` | seen    | whether it switches itself off when the mana does not reach for the next effect |
    | `GetNoPerplex()`                          | seen    | whether it can be used while the unit is perplexed |
</div>

## Price And Shop

<div align="center">
    | Call                     | Answers | What It Returns |
    |:-------------------------|:-------:|:----|
    | `GetValue()`             | seen    | the gold which selling the item brings at this moment |
    | `GetCost()`              | seen    | the gold which this item costs without its parts, which is the price of the recipe for one which has parts |
    | `GetTotalCost()`         | seen    | the gold which the item costs with all its parts |
    | `GetInitialStock()`      | seen    | how many of it the shop has at the start |
    | `GetMaxStock()`          | seen    | how many of it the shop can have at most |
    | `GetInitialStockDelay()` | seen    | the time until the shop has the first ones, in milliseconds |
    | `GetRestockDelay()`      | seen    | the time until the shop gets another one, in milliseconds |
    | `GetNoPurchase()`        | seen    | whether it cannot be bought |
    | `GetNoSell()`            | seen    | whether it cannot be sold |
    | `GetNoStash()`           | seen    | whether it cannot be put into the stash |
    | `GetNoDrop()`            | seen    | whether it cannot be dropped |
</div>

## What Happens To It

<div align="center">
    | Call                           | Answers | What It Returns |
    |:-------------------------------|:-------:|:----|
    | `GetDropOnDeath()`             | seen    | whether it falls to the ground when the unit dies |
    | `GetDropOnDeathFromOpponent()` | seen    | whether it falls to the ground when an opponent kills the unit |
    | `GetBindOnPickup()`            | seen    | whether it belongs to the first player who picks it up |
    | `GetAllowSharing()`            | seen    | whether another player than its buyer can use it |
    | `GetAllowTransfer()`           | seen    | whether a unit which does not own it can hand it to another one |
    | `GetAllowDisassemble()`        | seen    | whether it can be taken apart into its parts |
    | `GetAutoAssemble()`            | seen    | whether its parts turn into it without a recipe |
    | `GetDestroyOnEmpty()`          | seen    | whether it disappears with its last charge |
    | `GetRechargeable()`            | seen    | whether another one of the same kind adds its charges to it |
    | `GetAutoRecharge()`            | seen    | the value of the `autorecharge` attribute in its definition, which nothing in the game uses |
    | `GetUnkillable()`              | seen    | whether it cannot be destroyed |
</div>

## Modifiers

<div align="center">
    | Call                     | Answers | What It Returns |
    |:-------------------------|:-------:|:----|
    | `HasModifierKey(name)`   | seen    | whether the item has the modifier with this name at the moment; `false` for one which only depends on a `condition` |
    | `GetActiveModifierKey()` | seen    | the name of the modifier which the game has set on the item itself; an empty text for none, also while a state of the unit changes the item, so ask `HasModifierKey` |
</div>

## Items Which Are Not In Use

The cost, the ranges, the cast times, and nearly all the calls which answer with `true` or `false` return 0 or `false` for an item which its player may not use, or which is not put together. Ask the [item definition](/docs/modding/bots/api/item-definition) for the value itself.
