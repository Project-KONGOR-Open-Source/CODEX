---
sidebar_position: 6
id: unit
title: Unit
description: Bot Logic API Unit
slug: ./unit
---

# Unit

A unit is anything on the map which can have health: a hero, a creep, a neutral creep, a courier, a summoned creature, a ward, a building, or a tree. All of them have the same calls. A call which only makes sense for a hero logs a warning and returns nothing for any other unit.

A script gets its own hero with `object:GetHeroUnit()`, the heroes of a team with `HoN.GetHeroes()`, and the units of an area with `HoN.GetUnitsInRadius()` or the bot brain's `GetLocalUnits()`.

The column "Answers" uses the words from the [Conventions](/docs/modding/bots/api/conventions#what-a-call-answers). "Buildings always" means that the call also answers about a building which the team does not see, since the map shows it to everybody.

## Identity

<div align="center">
    | Call                 | Answers                      | What It Returns |
    |:---------------------|:----------------------------:|:----|
    | `IsValid()`          | always                       | whether the unit is still there |
    | `GetTypeName()`      | always                       | the name of the unit in the game's files, such as `Hero_Frosty` |
    | `GetDisplayName()`   | always                       | an empty text on a match server, which does not load the names that players see; use `GetTypeName()` |
    | `GetUniqueID()`      | always                       | a number which no other unit of the match has or gets |
    | `GetTeam()`          | always                       | the number of the unit's team |
    | `GetOwnerPlayerID()` | scoreboard                   | the number of the player who owns the unit, and nothing for a unit without a player |
    | `IsBotControlled()`  | scoreboard, buildings always | whether the unit's player is a bot |
    | `GetBoundsRadius()`  | always                       | how far the unit reaches from its centre, in game units; out of sight, the radius which it has by itself |
</div>

:::note
    The unique ID is the one place where the API tells a script more than a player could know. An illusion has a unique ID of its own, so a script can tell the illusions of an enemy from the hero by comparing the ID with those of the heroes from `HoN.GetHeroes`. No player can do that, and a fair bot does not do it either.
:::

## What It Is

<div align="center">
    | Call               | Answers | What It Returns |
    |:-------------------|:-------:|:----|
    | `IsHero()`         | always  | whether the unit is a hero, or the illusion of one |
    | `IsBuilding()`     | always  | whether the unit is a building |
    | `IsTower()`        | always  | whether the unit is a tower |
    | `IsRax()`          | always  | whether the unit is a barracks |
    | `IsBase()`         | always  | whether the unit is the main building of a base |
    | `IsShop()`         | always  | whether the unit is a shop |
    | `IsUnitType(type)` | always  | whether the unit has this type, such as `'Courier'`, `'Well'`, or `'MeleeRax'`; the types of a unit are in the `unittype` attribute of its definition in the game's files; an illusion of the bot's own team has none, while one of another team answers as its hero |
</div>

## Life

<div align="center">
    | Call                 | Answers                      | What It Returns |
    |:---------------------|:----------------------------:|:----|
    | `IsAlive()`          | scoreboard, buildings always | whether the unit is alive |
    | `GetStatus()`        | seen, buildings always       | the unit's status as a text: `Active` when it is alive, or `Dead`, `Corpse`, `Hidden`, or `Dormant` |
    | `GetHealth()`        | seen                         | the health |
    | `GetMaxHealth()`     | seen, buildings always       | the highest health which the unit can have at the moment |
    | `GetHealthPercent()` | seen                         | the health as a share from 0 to 1 |
    | `GetHealthRegen()`   | seen                         | the health which comes back in a second |
    | `GetMana()`          | seen                         | the mana |
    | `GetMaxMana()`       | seen                         | the highest mana which the unit can have at the moment |
    | `GetManaPercent()`   | seen                         | the mana as a share from 0 to 1; 1 for a unit which has no mana at all |
    | `GetManaRegen()`     | seen                         | the mana which comes back in a second |
</div>

For a hero only:

<div align="center">
    | Call                        | Answers    | What It Returns |
    |:----------------------------|:----------:|:----|
    | `GetRemainingRespawnTime()` | scoreboard | the time until the hero comes back to life, in milliseconds; 0 while it is alive |
    | `GetBuyBackCost()`          | scoreboard | the gold which it costs to buy the hero back |
    | `GetNumBuyBacks()`          | seen       | how many times the hero was bought back in this match |
</div>

## Position And Movement

<div align="center">
    | Call                | Answers                | What It Returns |
    |:--------------------|:----------------------:|:----|
    | `GetPosition()`     | seen, buildings always | the position as a [Vector3](/docs/modding/bots/api/vector3) |
    | `GetHeading()`      | seen, buildings always | the direction in which the unit looks, as a Vector3 of the length 1 which lies on the ground |
    | `GetMoveSpeed()`    | seen                   | the speed with all bonuses and slows, in game units per second |
    | `GetFlying()`       | seen                   | whether the unit flies |
    | `GetCliffwalking()` | seen                   | whether the unit can cross cliffs |
    | `GetTreewalking()`  | seen                   | whether the unit can walk through trees |
    | `GetUnitwalking()`  | seen                   | whether the unit can walk through other units |
    | `GetSightRange()`   | own                    | how far the unit sees, in game units, by day or by night, whichever it is at the moment |
</div>

There is no call for where an enemy was last seen. A bot which wants to know that has to remember the positions itself.

## Attack

<div align="center">
    | Call                                                     | Answers                | What It Returns |
    |:---------------------------------------------------------|:----------------------:|:----|
    | `GetCanAttack()`                                         | seen, buildings always | whether the unit is one which can attack at all |
    | `GetAttackType()`                                        | always                 | `melee` or `ranged`; out of sight, the attack type which the unit has by itself |
    | `GetAttackRange()`                                       | seen, buildings always | how far the unit's attack reaches, in game units, measured between the edges of the two units and not between their centres |
    | `GetAttackSpeed()`                                       | seen, buildings always | the attack speed as a factor, where 1 is the speed without any bonus |
    | `GetAttackDamageMin()`, `GetAttackDamageMax()`           | seen                   | the lowest and the highest damage of an attack, without the bonuses from items and states |
    | `GetFinalAttackDamageMin()`, `GetFinalAttackDamageMax()` | seen                   | the same with all bonuses |
    | `GetBaseDamage()`                                        | seen                   | a **random** number between the lowest and the highest damage, a different one at every call |
    | `GetAdjustedAttackActionTime()`                          | seen                   | the time from the start of the attack to the hit, or to the launch of the projectile, in milliseconds, at the present attack speed |
    | `GetAdjustedAttackDuration()`                            | seen                   | the time which the whole movement of the attack takes, in milliseconds, at the present attack speed |
    | `GetAdjustedAttackCooldown()`                            | seen                   | the time from one attack to the next, in milliseconds, at the present attack speed |
    | `GetAttackProjectileSpeed()`                             | own                    | the speed of the projectile, in game units per second; for a unit without a projectile nothing, with a warning |
    | `IsAttackReady()`                                        | seen                   | whether the time from the last attack to the next one is over |
    | `GetAttackTarget()`                                      | seen                   | the unit which this one attacks; nothing if there is none, or if it is an enemy and the bot's team does not see the target |
</div>

The damage does not take the target's armour into account. Multiply it by `1 - target:GetPhysicalResistance()` to get what a normal attack takes from the target's health.

## Defence

<div align="center">
    | Call                                      | Answers                | What It Returns |
    |:------------------------------------------|:----------------------:|:----|
    | `GetArmor()`                              | seen, buildings always | the armour |
    | `GetMagicArmor()`                         | seen, buildings always | the magic armour |
    | `GetPhysicalResistance()`                 | seen                   | the share of physical damage which the armour takes away, up to 1; below 0 for negative armour, which adds damage |
    | `GetMagicResistance()`                    | seen                   | the same for magic damage |
    | `GetEvasionMelee()`, `GetEvasionRanged()` | own                    | the chance to evade the attack of a melee or a ranged unit, from 0 to 1; with several sources, only the highest one counts |
    | `GetLifeSteal()`                          | own                    | the share of the damage which comes back as health |
    | `IsInvulnerable()`                        | seen                   | whether nothing can harm the unit |
    | `IsMagicImmune()`                         | seen                   | whether the unit is immune to magic |
    | `IsPhysicalImmune()`                      | seen                   | whether the unit is immune to physical damage |
</div>

## States

<div align="center">
    | Call              | Answers | What It Returns |
    |:------------------|:-------:|:----|
    | `HasState(name)`  | seen    | whether the unit has the state with this name from the game's files, such as `State_HealthPotion`; for an unknown name nothing, with a warning |
    | `IsStunned()`     | seen    | whether the unit is stunned |
    | `IsSilenced()`    | seen    | whether the unit cannot use abilities |
    | `IsPerplexed()`   | seen    | whether the unit cannot use items |
    | `IsDisarmed()`    | seen    | whether the unit cannot attack |
    | `IsImmobilized()` | seen    | whether the unit cannot walk |
    | `IsStealth()`     | seen    | whether the unit is invisible, and nothing reveals it |
</div>

A unit has a fixed number of places for its states, and `HasState` does not look at the last one, so it can miss a state on a unit which has very many.

## What It Is Doing

<div align="center">
    | Call               | Answers | What It Returns |
    |:-------------------|:-------:|:----|
    | `IsChanneling()`   | seen    | whether the unit channels an ability or an item |
    | `GetBehavior()`    | own     | the order which the unit is carrying out, as a [behaviour](/docs/modding/bots/api/behaviour-and-action-state); nothing when it has none |
    | `GetActionState()` | seen    | the unit itself, which is no help; use `GetBehavior()` |
</div>

## Hero And Match Statistics

For a hero only. An illusion answers for the hero's player.

<div align="center">
    | Call                             | Answers                      | What It Returns |
    |:---------------------------------|:----------------------------:|:----|
    | `GetLevel()`                     | scoreboard, buildings always | the level; this one also answers for other units |
    | `GetExperienceForCurrentLevel()` | scoreboard                   | the total experience which the hero needed for its present level; at the highest level, the one for the level before it |
    | `GetExperienceForNextLevel()`    | scoreboard                   | the total experience which the hero needs for its next level |
    | `GetXPM()`                       | own                          | the experience which the hero has got in each minute of the match |
    | `GetPrimaryAttribute()`          | always                       | `str`, `agi`, or `int`; out of sight, the attribute which the hero has by itself |
    | `GetStats()`                     | seen                         | a table with the hero's attributes under `Strength`, `Agility`, and `Intelligence`, and in the same order under 1 to 3 |
    | `GetKDA()`                       | scoreboard                   | a table with the player's kills, deaths, and assists under `nKills`, `nDeaths`, and `nAssists`, and in the same order under 1 to 3 |
    | `GetCreepKills()`                | own                          | how many creeps the player has killed, denied ones included |
    | `GetCreepDenies()`               | own                          | how many creeps the player has denied |
    | `GetNeutralKills()`              | own                          | how many neutral creeps the player has killed |
    | `GetWardsPlaced()`               | own                          | how many wards the player has placed |
    | `GetAbilityPointsAvailable()`    | own                          | how many points the hero has left for learning abilities |
</div>

There is no call for the experience which a hero has at the moment.

## Abilities

<div align="center">
    | Call               | Answers | What It Returns |
    |:-------------------|:-------:|:----|
    | `GetAbility(slot)` | own     | the [ability](/docs/modding/bots/api/ability) in this place, from 0 to 12, and nothing for an empty place |
</div>

The first four places, 0 to 3, hold the four abilities which a player sees, in the same order. The attribute bonus follows in place 4. The rest hold hidden abilities, the taunt, and others which only some units have.

## Items

A unit has places for its items, which these calls number from 1: the backpack from 1 to 6, two places for consumables, 7 and 8, and the stash from 9 to 14.

<div align="center">
    | Call                                     | Answers | What It Returns |
    |:-----------------------------------------|:-------:|:----|
    | `GetItem(slot)`                          | seen    | the [item](/docs/modding/bots/api/item) in this place, from 1 to 14; for an empty place nothing, with a warning |
    | `GetInventory([includeStash])`           | seen    | a table with the items, under the numbers of their places; with `true`, those in the stash too |
    | `FindItemInInventory(name)`              | seen    | a list of all the items with this name, which is empty if there are none; for an unknown name nothing, with a warning |
    | `GetRemainingCooldownTime(item)`         | own     | how long all items of a kind stay on cooldown for the unit, in milliseconds; `item` is a name or an [item definition](/docs/modding/bots/api/item-definition) |
    | `GetItemComponentsRemaining(definition)` | own     | a list with the definitions of the parts which the unit still needs for an item |
    | `GetItemCostRemaining(definition)`       | own     | the gold which these parts cost |
    | `GetStashAccess()`                       | seen    | whether the unit can reach the stash, because it is at its team's base shop, or dead, if the rules allow shopping while dead |
    | `CanAccess(item)`                        | own     | whether the unit can reach this item of its own team |
</div>

The stash is private to its team, so the calls never tell anything about an enemy's.

An empty place leaves a hole in the table of `GetInventory`. Neither `ipairs` nor `#` works on it, so use `pairs`, or count through the places:

```lua
local inventory = hero:GetInventory()

for slot = 1, 8 do
    local item = inventory[slot]

    if item ~= nil then
        Echo(slot .. ': ' .. item:GetTypeName())
    end
end
```

### Buying And Moving Items

These calls are for the bot's own units. None of them says whether it worked.

<div align="center">
    | Call                         | Answers | What It Does |
    |:-----------------------------|:-------:|:----|
    | `PurchaseRemaining(item)`    | order   | buys every missing part of an item, by its name or its definition, from the shops which the unit can reach; leaves out what it cannot reach or cannot pay |
    | `Sell(item)`                 | order   | sells an item which the unit has |
    | `SellBySlot(slot)`           | order   | sells the item in a place, but numbers the places in its own way: 1 to 6 is the backpack, and 7 to 12 the stash |
    | `SwapItems(slot, otherSlot)` | order   | swaps the items in two places, with the numbers of `GetItem`; a second place in the stash comes out two places too high, so put the place in the stash first |
</div>

A purchase lands in the backpack when the hero stands at the shop, and in the stash otherwise. A hero reaches the shop a moment after it enters the map, so ask `GetStashAccess()` before the first purchase, as the example in [Writing A Bot](/docs/modding/bots/writing-a-bot#the-root-script) does.

## Denying

<div align="center">
    | Call                     | Answers | What It Returns |
    |:-------------------------|:-------:|:----|
    | `IsDeniable()`           | seen    | whether the bot can deny the unit at the moment, because it is one of its own team and its health is low enough |
    | `HasDeniablePotential()` | always  | the same without looking at the health: whether the unit is one which the bot could deny |
</div>

How low the health has to be is in `g_denyCreepHealthPercent`, `g_denyHeroHealthPercent`, and `g_denyBuildingHealthPercent` in the game's settings.

## Sharing

<div align="center">
    | Call          | Answers | What It Does |
    |:--------------|:-------:|:----|
    | `TeamShare()` | order   | lets every player of the unit's team give orders to the unit, which no call takes back; for a unit which does not take orders from the bot, it logs a warning and does nothing |
</div>
