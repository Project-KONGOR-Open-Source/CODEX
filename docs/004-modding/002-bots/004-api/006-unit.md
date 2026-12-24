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
    | `GetUniqueID()`      | always                       | a number which no other unit of the match has or gets, not even the illusion of a hero |
    | `GetTeam()`          | always                       | the number of the unit's team |
    | `GetOwnerPlayerID()` | scoreboard                   | the number of the player who owns the unit, and nothing for a unit without a player |
    | `IsBotControlled()`  | scoreboard, buildings always | whether the unit's player is a bot |
    | `GetBoundsRadius()`  | always                       | how far the unit reaches from its centre, in game units; out of sight, the radius which it has by itself |
</div>

### Which Hero Is It

An enemy hero in sight can be an illusion, and the game does not show a player which one it is. The unique ID would tell a script, because `HoN.GetHeroes` has only the IDs of the real heroes. A fair bot therefore never compares the unique ID of an enemy in sight with the ones from `HoN.GetHeroes`, and never uses it to look the enemy up in that table.

Compare the name instead, which is the same for a hero and its illusions:

```lua
local function FindHero(unit)
    for _, hero in pairs(HoN.GetHeroes(unit:GetTeam())) do
        if hero:GetTypeName() == unit:GetTypeName() then
            return hero
        end
    end
end
```

This finds the hero which the unit looks like, for example to ask for its level or its score. In a match where a team can have the same hero more than once, it finds only one of them.

## What It Is

<div align="center">
    | Call               | Answers | What It Returns |
    |:-------------------|:-------:|:----|
    | `IsHero()`         | always  | whether the unit is a hero, or the illusion of one |
    | `IsBuilding()`     | always  | whether the unit is a building |
    | `IsTower()`        | always  | whether the unit is a tower; `false` for the [building which attacks enemies at the well](/docs/modding/bots/api/hon#choosing-what-getunitsinradius-returns) |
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
    | `GetMoveAngle()`    | seen                   | how many degrees away from its way the unit may look when it begins to walk; 180 for a unit which cannot turn; does not say whether the unit can walk |
    | `GetFlying()`       | seen                   | whether the unit flies |
    | `GetCliffwalking()` | seen                   | whether the unit can cross cliffs |
    | `GetTreewalking()`  | seen                   | whether the unit can walk through trees |
    | `GetUnitwalking()`  | seen                   | whether the unit can walk through other units |
    | `GetSightRange()`   | own                    | how far the unit sees, in game units, by day or by night, whichever it is at the moment |
</div>

Out of sight, the position of an enemy is `nil`. To know where an enemy was last seen, save its position in every frame in which the bot's team sees it.

## Attack

<div align="center">
    | Call                                                     | Answers                | What It Returns |
    |:---------------------------------------------------------|:----------------------:|:----|
    | `GetCanAttack()`                                         | seen, buildings always | whether the unit is one which can attack at all |
    | `GetAttackType()`                                        | always                 | `melee` or `ranged`; out of sight, the attack type which the unit has by itself |
    | `GetAttackRange()`                                       | seen, buildings always | the range of the unit's attack, in game units, to which the size of the two units is added, as [described below](#the-reach-of-an-attack) |
    | `GetAttackSpeed()`                                       | seen, buildings always | the attack speed as a factor, where 1 is the speed without any bonus |
    | `GetAttackDamageMin()`, `GetAttackDamageMax()`           | seen                   | the lowest and the highest damage of an attack, without the bonuses from items and states |
    | `GetFinalAttackDamageMin()`, `GetFinalAttackDamageMax()` | seen                   | the same with all bonuses |
    | `GetBaseDamage()`                                        | seen                   | a **random** number between the lowest and the highest damage, a different one at every call |
    | `GetAdjustedAttackActionTime()`                          | seen                   | the time from the start of the attack to the hit, or to the launch of the projectile, in milliseconds, at the present attack speed |
    | `GetAdjustedAttackDuration()`                            | seen                   | the time which the whole movement of the attack takes, in milliseconds, at the present attack speed |
    | `GetAdjustedAttackCooldown()`                            | seen                   | the time from one attack to the next, in milliseconds, at the present attack speed |
    | `GetAttackProjectileSpeed()`                             | own                    | the speed of the projectile, in game units per second; for a unit without a projectile nothing, with a warning |
    | `IsAttackReady()`                                        | seen                   | whether the time from the last attack to the next one is over; also `true` for an enemy whose last hit the bot's team did not see |
    | `GetAttackTiming()`                                      | seen                   | a table with the time at which the unit's attack hits, and the time from which it can attack again, as [described below](#when-an-attack-hits) |
    | `GetActionAngle()`                                       | seen                   | how many degrees away from its target the unit may look when it begins to swing; 180 for a unit which cannot turn or cannot walk |
    | `GetAttackMultiplier(target)`                            | seen, buildings always | the factor by which the kinds of the two units change the damage of an attack, such as that of a hero on a building |
    | `GetMissChance(target[, position])`                      | seen                   | the chance that an attack on the target does nothing, from 0 to 1, as [described below](#the-chance-to-miss) |
    | `GetTargetPriorities(target)`                            | seen                   | a table which says how much the unit wants to attack the target, as [described below](#how-a-unit-ranks-its-targets) |
    | `GetAttackTarget()`                                      | seen                   | the unit which this one attacks; nothing if there is none, or if it is an enemy and the bot's team does not see the target |
</div>

The calls with a target answer only while the bot's team sees both units. For `GetAttackMultiplier`, a building always counts as seen.

### The Damage Of An Attack

The damage in the table does not take the target into account. This gives about what a normal attack of the bot's hero takes from the target's health, and nothing while the team does not see the target:

```lua
local function GetAttackLoss(hero, target)
    local resistance = target:GetPhysicalResistance()

    if resistance == nil then
        return nil
    end

    local damage = (hero:GetFinalAttackDamageMin() + hero:GetFinalAttackDamageMax()) / 2

    return damage * hero:GetAttackMultiplier(target) * (1 - resistance)
end
```

Abilities and scripts of the attacker can change the damage further. A tower, for example, ignores a part of the armour.

### The Reach Of An Attack

`GetAttackRange()` alone is too short, because the game adds the size of both units to it. The size of a unit is its bounds radius times the square root of 2:

```lua
local function IsInReach(attacker, target)
    local range = attacker:GetAttackRange()
    local position = attacker:GetPosition()
    local targetPosition = target:GetPosition()

    -- The Team Does Not See One Of The Two
    if range == nil or position == nil or targetPosition == nil then
        return false
    end

    local reach = range + math.sqrt(2) * (attacker:GetBoundsRadius() + target:GetBoundsRadius())

    return Vector3.Distance2D(position, targetPosition) <= reach
end
```

The distance is the one between the centres of the two units, on the ground.

### When An Attack Hits

The table of `GetAttackTiming` has two fields. Both are times on the clock of `HoN.GetGameTime()`:

- **`impactTime`** is when the swing in progress hits, or launches its projectile. It is `nil` while the unit does not swing, and while it only turns to its target.
- **`readyTime`** is when the unit can begin its next swing. It is `nil` when the unit can begin at once. During a swing, it is the time for the swing after this one. A swing which is broken off leaves the unit ready at once.

For an enemy whose last hit the bot's team did not see, `readyTime` is `nil` too, because a player could not know it either. A hit out of the fog of war counts as unseen. An attack ability which was ordered by itself has no `impactTime`.

Neither time takes into account that the unit is stunned or cannot attack for another reason. The bots think before the units act, so a bot sees the result of a hit one frame after `impactTime`.

### The Chance To Miss

`GetMissChance` says how likely it is that an attack does nothing when the unit launches it at this moment. With a `position`, the answer is for an attack from there, while the target stays where it is. The height of `position` does not matter, because the call takes the height of the ground there. A position outside the map gives nothing.

The call puts these together:

- how often the attacker misses by itself
- how often the target evades
- for a ranged attacker, the higher ground on which the target stands, but not in a match with Casual rules

It leaves these out:

- abilities, items, and gadgets whose own script decides about a single hit, such as an item which sometimes makes its owner hit in any case, or a ward, which no attack misses
- the abilities and the hidden states of an enemy, which a player cannot see

The answer is 0 for a unit which never misses. It is also 0 for a lane creep which shoots at a creep of the other team. When the attacker launches a projectile, the evasion of the target counts at the moment when the projectile arrives, and everything else at the moment when it is launched.

### How A Unit Ranks Its Targets

Creeps, towers, and other units which attack by themselves choose the target with the highest rank. `GetTargetPriorities` gives the four ranks which a target has for a unit. Each of them counts only up to a certain distance:

<div align="center">
    | Field       | Counts While The Target Is |
    |:-----------:|:----|
    | `aggro`     | inside the range in which the unit notices enemies |
    | `attack`    | inside the unit's attack range |
    | `proximity` | inside a range close to the unit, which only some units have |
    | `current`   | inside the unit's attack range, and already the one which the unit attacks |
</div>

The game subtracts a number for the distance from each rank except `current`: 0 for a target right beside the unit, and 1 for a target at the end of the range. The highest result is the rank of the target, so of two targets of the same kind, the unit chooses the nearer one. The numbers in the table are the ones before this subtraction, so a script can also calculate with positions which the units have not reached yet.

The four fields are always numbers. When a unit does not have one of the ranges, the number is far below all others. A gadget has the same rank at every distance.

Some rules are part of the numbers:

- a ranged lane creep, but not a siege creep, prefers every target which is neither a hero nor controlled by one, so it usually attacks a hero only when nothing else is in its range
- a building prefers the target which it already attacks, unless this is a siege creep

Other rules are not part of the numbers:

- For a tower and for a ranged lane creep, but not for a siege creep, a hero counts much more for a short while after it has begun to swing at another hero, whether or not the swing hits. The same is true for units which a hero controls.
- A lane creep which was [drawn by an attack on a hero](/docs/modding/bots/api/hon#drawing-lane-creeps) does not look at the ranks.
- A neutral creep which is hit while it stands in its camp goes for the attacker until its next search. One which already chases a unit does not.
- The numbers do not say whether the unit may attack the target at all.

[`HoN.GetTargetSearchInterval`](/docs/modding/bots/api/hon#how-units-choose-their-targets) says how often a unit looks for a new target.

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
    | `GetStates()`     | seen    | a list of the states which the game shows on the unit, each a table with its `name` and its `remainingTime` in milliseconds, which is `nil` for a state without an end |
    | `IsStunned()`     | seen    | whether the unit is stunned |
    | `IsSilenced()`    | seen    | whether the unit cannot use abilities |
    | `IsPerplexed()`   | seen    | whether the unit cannot use items |
    | `IsDisarmed()`    | seen    | whether the unit cannot attack |
    | `IsImmobilized()` | seen    | whether the unit cannot walk |
    | `IsStealth()`     | seen    | whether the unit is invisible, and nothing reveals it |
</div>

Some states are hidden, which means that the game does not show them on the unit. `GetStates` never lists them, and `HasState` answers `false` for a hidden state of an enemy. For a unit of the bot's own team, `HasState` also finds hidden states, but not the ones which a unit of another team has caused, or a unit which is gone. The players of the team could not know of those.

## What It Is Doing

<div align="center">
    | Call               | Answers | What It Returns |
    |:-------------------|:-------:|:----|
    | `IsChanneling()`   | seen    | whether the unit channels an ability or an item |
    | `GetBehavior()`    | own     | the order which the unit is carrying out, as a [behaviour](/docs/modding/bots/api/behaviour-and-action-state); nothing when it has none |
    | `GetActionState()` | seen    | `Moving`, `Attacking`, or `Casting` as a text, and an empty text for a unit which does none of these |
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

A script can get the experience which a hero needs for a level, but not the experience which it has at the moment.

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
    | `FindItemInInventory(name)`              | seen    | a list of all the items with this name, those in the stash of the bot's own team included, which is empty if there are none; for an unknown name nothing, with a warning |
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
    | `SwapItems(slot, otherSlot)` | order   | swaps the items in two places, with the numbers of `GetItem` |
</div>

A finished item which the unit already has does not count as a part. `PurchaseRemaining`, `GetItemCostRemaining`, and `GetItemComponentsRemaining` then start with a second one, or with the next level of an item which has several. Look into the unit's inventory first, and into the courier's if the bot uses one. The recipe of an item has the same name, but its `IsRecipe()` is `true`, and an item which became a part of another one is no longer found.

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
