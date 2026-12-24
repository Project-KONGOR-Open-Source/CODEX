---
sidebar_position: 4
id: bot-brain
title: Bot Brain
description: Bot Logic API Bot Brain
slug: ./bot-brain
---

# Bot Brain

The bot brain is the bot itself. It stands for the bot's player, so it picks the hero, gives the orders, and talks in the chat. The match server runs one for each bot.

A script gets its bot brain as `object` while its file loads, and as the first argument of its [callbacks](/docs/modding/bots/api/callbacks-and-events), which is why the examples call it `self`. It is also a table, in which the script keeps whatever it likes.

The column "Answers" uses the words from the [Conventions](/docs/modding/bots/api/conventions#what-a-call-answers). Everything here is about the bot itself, so most of it is "own": there is no way to get the bot brain of an enemy through the API.

## The Bot And Its Player

<div align="center">
    | Call               | Answers | What It Returns |
    |:-------------------|:-------:|:----|
    | `GetHeroUnit()`    | own     | the bot's hero as a [unit](/docs/modding/bots/api/unit), alive or dead; nothing before the hero is on the map |
    | `GetTeam()`        | own     | the number of the bot's team |
    | `GetPlayerID()`    | own     | the number of the bot's player, which is the one that `unit:GetOwnerPlayerID()` returns for its units |
    | `GetName()`        | own     | the name of the bot's player, as the other players see it |
    | `GetGold()`        | own     | the gold which the bot has |
    | `GetGoldEarned()`  | own     | all the gold which the bot has got so far, spent or not, with its starting gold |
    | `GetGPM()`         | own     | the gold which the bot has earned in each minute of the match, without its starting gold; 0 before the match has begun |
    | `CanSeeUnit(unit)` | own     | whether the bot's team sees the unit; also `true` for a tree which is standing [as far as the team knows](/docs/modding/bots/api/hon#trees-which-fell-out-of-sight) |
</div>

## Units

<div align="center">
    | Call                     | Answers | What It Returns |
    |:-------------------------|:-------:|:----|
    | `GetLocalUnits()`        | seen    | a table with the units around the bot's hero, keyed by unique ID |
    | `GetLocalUnitsSorted()`  | seen    | the same units in groups, under the names which `HoN.GetUnitsInRadius` uses for [its second table](/docs/modding/bots/api/hon#choosing-what-getunitsinradius-returns) |
    | `GetControllableUnits()` | own     | a table with two tables, both keyed by unique ID: `AllUnits` has every unit which the bot can give orders to, apart from its hero, and `InventoryUnits` the ones among them which can carry items |
</div>

The match server collects these units once in a frame, before the bots think, so the calls cost nothing. They return nothing while the script's file loads, or while the bot has no hero. The radius is always the same; use `HoN.GetUnitsInRadius` for another one. The hero itself, power-ups, critters, and gadgets which the bot does not control, such as wards, are left out. The units which the bot controls are in it at any distance. Enemies are only in it while the team sees them, but buildings always are. `GetLocalUnitsSorted` also leaves allied couriers out of `AllyCreeps`. `HoN.GetUnitsInRadius` gives both, the gadgets and the couriers.

## Choosing A Hero

These calls matter only to a bot which picks a hero by itself during hero selection. The match server gives a bot from a definition with a `heroname` that hero.

<div align="center">
    | Call                        | Answers | What It Does |
    |:----------------------------|:-------:|:----|
    | `CanSelectHero(name)`       | own     | returns whether the bot can pick this hero at the moment; for an unknown name nothing, with a warning |
    | `SelectHero(name)`          | order   | picks the hero |
    | `SelectPotentialHero(name)` | order   | picks the hero too, exactly as `SelectHero` does, although its name says otherwise |
    | `GetPotentialHero()`        | own     | returns the name of the hero which the bot has pointed at, and nothing if there is none |
    | `HasSelectedHero()`         | own     | returns whether the bot has picked a hero |
    | `IsHeroLocked()`            | own     | returns whether the bot's pick is final |
    | `Ready()`                   | order   | says that the bot is ready for the match to go on |
</div>

:::note
    The match server does not call `onthink` during hero selection, so a script can only make these calls while its file loads.
:::

## Orders

An order goes the same way as one from a player's game client, and the match server checks it by the same rules. It carries out nothing which a player could not do, and it does not say whether it accepted the order. To see what became of an order, look at the unit's [behaviour](/docs/modding/bots/api/behaviour-and-action-state) in a later frame.

`unit` is the bot's hero, or another unit which it controls. The names of the kinds of orders, such as `'Attack'`, can be written in capital or small letters. An unknown one logs a warning, and nothing happens.

### Orders To Units

<div align="center">
    | Call                                                             | Answers | What It Does |
    |:-----------------------------------------------------------------|:-------:|:----|
    | `Order(unit, kind[, queue])`                                     | order   | `'Stop'` has the unit drop every order, and a hero then attacks by itself what comes near; `'Hold'` has it drop every order as well, but then it stands where it is and attacks **nothing** until it gets another order |
    | `OrderPosition(unit, kind, position[, queue, item, directPath])` | order   | `'Move'` walks to the position, `'Attack'` walks there and attacks every enemy on the way, and `'DropItem'` puts `item` on the ground there |
    | `OrderEntity(unit, kind, target[, queue, item, directPath])`     | order   | `'Attack'` attacks the target, `'Move'` follows it, `'Follow'` follows it and attacks the enemies which come near, `'Touch'` uses it or picks it up, and `'GiveItem'` hands `item` to it |
</div>

`queue` says what happens to the orders which the unit already has: `'none'`, which is the default, replaces them, `'front'` puts the order before them, and `'back'` after them. `directPath` as `true` walks in a straight line instead of around obstacles.

To stop a unit at once, call `Order` with `'Stop'` and without `queue`. With `'back'`, the unit first carries out the orders which it has. With `'front'`, it stands still for one frame, and then goes on with them.

### Orders To Abilities And Items

Which call an ability needs depends on what a player would do after pressing its key. The definition of the ability names this in its attribute `actiontype`, and the table gives the values which fit each call. During a match, [the value can change](#abilities-which-change). Each call has a twin for items.

<div align="center">
    | Call                                                                                                | Answers | For Abilities And Items Which |
    |:----------------------------------------------------------------------------------------------------|:-------:|:----|
    | `OrderAbility(ability[, queue])` and `OrderItem(item[, queue])`                                     | order   | need no target, work on the hero itself or everywhere, or are switched on and off: `no_target`, `target_self`, `self_position`, `facing`, `global`, `toggle`, `attack_toggle` |
    | `OrderAbilityEntity(ability, target[, queue])` and `OrderItemEntity(item, target[, queue])`         | order   | need a unit as their target: `target_entity`, `attack`, `target_dual`, `target_dual_position` |
    | `OrderAbilityPosition(ability, position[, queue])` and `OrderItemPosition(item, position[, queue])` | order   | need a position as their target: `target_position`, `target_cursor`, `target_dual`, `target_dual_position` |
    | `OrderAbilityVector(ability, start, end[, queue])` and `OrderItemVector(item, start, end[, queue])` | order   | need a line from one position to another: `target_vector` |
    | `OrderAbilityEntityVector(ability, target, delta[, queue])`                                         | order   | need a unit and a direction: `target_entity_vector`; `delta` is a vector which starts at the unit, and not a position; items have no such call |
    | `OrderAbility2(ability[, queue])` and `OrderItem2(item[, queue])`                                   | order   | do something on a right-click of their icon, which is to switch their automatic use on and off |
</div>

`queue` is a boolean here. As `true`, it puts the order after the ones which the unit already has.

A call which does not fit the target of the ability logs a warning and gives no order. A call for an ability or an item of another team gives no order either, and logs a warning only with the setting `sv_botDebugVision` on. `OrderAbilityPosition` and `OrderItemPosition` also refuse a position which is outside the map, closer than the ability's minimum range, or out of the team's sight for an ability which needs sight, and the warning gives the reason.

No call fits the value `passive`, because such an ability works by itself.

### Abilities Which Change

A modifier can change the `actiontype` of an ability or an item for a while, for example when a second use ends what the first one began. This function gives the value which holds at the moment. `definition` is what `HoN.GetDefinition(ability:GetTypeName())` returns, which a script should [read once and keep](/docs/modding/bots/api/hon#items-experience-and-definitions):

```lua
local function GetActionType(ability, definition)
    local actionType = definition.attributes.actiontype

    for _, child in ipairs(definition.children) do
        if child.attributes.actiontype ~= nil and ability:HasModifierKey(child.attributes.key) then
            actionType = child.attributes.actiontype
        end
    end

    return actionType
end
```

A few items change their `actiontype` through a modifier with the attribute `condition`, which the function does not notice. `Item_Evasion`, for example, is `passive` for a ranged hero, so ask `hero:GetAttackType()` before you use it.

### Orders At Trees

A tree is a target like any other, for example for an item which cuts trees down. A script cannot know whether a tree out of its team's sight is still standing. When a unit takes up an order at a tree which is gone, the order ends at once, before the unit walks or turns, and the call which gave the order says nothing about it. If other orders stand behind it, the unit goes on with them, for example when the order was put in front of them with `'front'`, or by an item which always goes in front, such as a hatchet. Otherwise, the unit has nothing left to do and stays where it is. As soon as the order has ended, `HoN.GetTreesInRadius` no longer lists the tree for any bot of the team. An order which the unit could not carry out at a standing tree either, because it is stunned or the item is on cooldown, tells nothing about the tree. The page of `HoN` [says more about such trees](/docs/modding/bots/api/hon#trees-which-fell-out-of-sight).

## Chat

<div align="center">
    | Call                                 | Answers | What It Does |
    |:-------------------------------------|:-------:|:----|
    | `Chat(text)`                         | order   | writes to everybody in the match; a long text is cut |
    | `ChatTeam(text)`                     | order   | writes to the bot's team |
    | `SendBotMessage(toAll, key, tokens)` | order   | writes a message from the game client's string table for bots, in the language of each player who reads it: `toAll` is whether both teams see it, `key` is the message's key in `interface_bots_en.str`, and `tokens` is a table with the texts to fill in |
</div>

`SendBotMessage` returns the last of its arguments, which means nothing.

## Sharing Control

<div align="center">
    | Call                                       | Answers | What It Does |
    |:-------------------------------------------|:-------:|:----|
    | `ShareControl(player, share, fullControl)` | order   | lets another player of the bot's team give orders to the bot's units, or takes this permission back |
</div>

- `player` is the [player](/docs/modding/bots/api/behaviour-and-action-state#players) whom a behaviour's `GetIssuedPlayer()` returns. For the bot itself and for a player of the other team, the call logs a warning, and nothing happens.
- `share` is `true` to give the permission, and `false` to take it back.
- `fullControl` is `true` for all units of the bot. With `false`, the permission is only for the units whose definition allows it, such as couriers.

`ShareControl(player, false, true)` takes back the permission for all units, but the player keeps the one for couriers. `ShareControl(player, false, false)` takes back both.

This gives a player of the team who has just given an order to `ally` control over the bot's courier:

```lua
local behaviour = ally:GetBehavior()
local player = behaviour ~= nil and behaviour:GetIssuedPlayer()

if player and not self.hasSharedControl then
    self.hasSharedControl = true
    self:ShareControl(player, true, false)
end
```
