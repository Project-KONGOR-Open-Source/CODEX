---
sidebar_position: 7
id: behaviour-and-action-state
title: Behaviour And Action State
description: Bot Logic API Behaviour And Action State
slug: ./behaviour-and-action-state
---

# Behaviour And Action State

A behaviour is the order which a unit is carrying out, such as moving to a position or attacking a unit. Every order becomes one, and the match server also creates some by itself, such as that of a unit which defends itself. An action state is one level below: it is the attack, the cast, or the movement which the unit is busy with on behalf of its behaviour.

A script gets a behaviour with `unit:GetBehavior()`, and the action states from the behaviour:

```lua
local behaviour = hero:GetBehavior()

if behaviour ~= nil then
    local attack = behaviour:GetAttackingActionState()

    -- The Attack Has Begun, But The Hit Is Still To Come, So Another Order Would Waste It
    if attack ~= nil and attack:IsActive() and not attack:IsCompleted() then
        return
    end
end
```

Ask for the behaviour again in every frame, and do not keep it. A behaviour ends with its order, and every call on a behaviour which is gone raises an error, apart from `IsValid()`.

The column "Answers" uses the words from the [Conventions](/docs/modding/bots/api/conventions#what-a-call-answers). A bot cannot look into the orders of another team's units, whether it sees them or not, just as a player cannot.

## Behaviours

<div align="center">
    | Call                        | Answers | What It Returns |
    |:----------------------------|:-------:|:----|
    | `IsValid()`                 | always  | whether the behaviour is still there |
    | `GetType()`                 | own     | the kind of behaviour as a text, from the list below |
    | `GetOwnerUnit()`            | own     | the unit which has the behaviour |
    | `GetTarget()`               | own     | the unit at which the order is aimed; nothing for an order without one |
    | `GetAttackTarget()`         | own     | the unit which is being attacked, which can be another one than the target, such as while the unit walks to a position and attacks what it meets; nothing if there is none |
    | `GetGoalPosition()`         | own     | the position to which the unit is going, as a [Vector3](/docs/modding/bots/api/vector3) whose z is always 0; nothing while the target of the order is a unit which the bot's team does not see |
    | `GetMoving()`               | own     | whether the unit is on its way |
    | `IsTraveling()`             | own     | whether the behaviour is one which only moves the unit; `false` for `AttackMove` |
    | `IsIdle()`                  | own     | whether the unit has nothing to do, which is only ever so while it guards its place or looks for something to attack |
    | `IsChanneling()`            | own     | whether the behaviour channels an ability or an item |
    | `IsForced()`                | own     | whether an effect, and not the player, controls the unit for the moment |
    | `GetIssuedPlayer()`         | own     | the [player](#players) who gave the order; nothing if no player did |
    | `GetMovingActionState()`    | own     | the [action state](#action-states) of moving |
    | `GetAttackingActionState()` | own     | the action state of attacking |
    | `GetCastingActionState()`   | own     | the action state of using an ability or an item |
</div>

`GetType` returns one of these:

<div align="center">
    | Type                                    | The Unit |
    |:---------------------------------------:|:----|
    | `Move`, `Follow`                        | moves to a position, or follows a unit, which is what the order `'Move'` does with a unit as its target |
    | `Attack`                                | attacks a unit |
    | `AttackMove`                            | moves to a position and attacks every enemy on the way |
    | `AttackMoveLeash`                       | does the same along a lane, as creeps do, without leaving the lane too far |
    | `AttackFollow`                          | follows a unit and attacks the enemies near it |
    | `Hold`, `Stop`                          | stands where it is and attacks nothing, or has been told to stop |
    | `FollowGuard`                           | follows a unit and attacks the enemies which come near, which is what the order `'Follow'` does |
    | `Guard`, `GuardFollow`                  | guards a place, as creeps without a lane do, or a unit |
    | `Aggro`, `Assist`                       | attacks by itself, or helps an ally |
    | `Ability`                               | uses an ability or an item |
    | `DoubleActivateAbility`, `ForceChannel` | uses an ability or an item on itself, or is made to channel one |
    | `Touch`                                 | goes to something to use it or pick it up |
    | `GiveItem`, `DropItem`                  | hands an item to a unit, or puts it on the ground |
    | `Sentry`                                | keeps watch and attacks what comes into its range, as towers do |
    | `Wander`, `AggressiveWander`            | wanders about, or attacks what it meets while it does |
    | `Event`                                 | carries out a script of the game's files |
    | `Invalid`                               | has a behaviour which has no name, such as the one that moves items out of the stash |
</div>

## Players

The object which `GetIssuedPlayer` returns stands for a player, who can be a person or a bot. A script gives it to the bot brain's [`ShareControl`](/docs/modding/bots/api/bot-brain#sharing-control). The object has only one call of its own.

<div align="center">
    | Call        | Answers | What It Returns |
    |:------------|:-------:|:----|
    | `IsValid()` | always  | whether the player is still there |
</div>

## Action States

An action state is always there, whether or not the unit is doing the thing. It has no `IsValid`, so check the behaviour instead.

<div align="center">
    | Call              | Answers | What It Returns |
    |:------------------|:-------:|:----|
    | `IsActive()`      | own     | whether the unit is doing it at the moment |
    | `IsCompleted()`   | own     | whether the part which matters is done: the hit has landed or the projectile has left, or the ability has had its effect; always `false` for the movement |
    | `IsAllDone()`     | own     | whether the rest of the animation is done as well; always `false` for the movement |
    | `IsInterrupted()` | own     | whether the cast was interrupted; always `false` for the attack and the movement |
    | `IsCommitted()`   | own     | always `false`, since nothing in the game sets it |
    | `IsAttackReady()` | own     | the same as `unit:IsAttackReady()` for the unit which it belongs to, whatever the action state is about |
</div>
