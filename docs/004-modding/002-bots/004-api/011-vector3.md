---
sidebar_position: 11
id: vector3
title: Vector3
description: Bot Logic API Vector3
slug: ./vector3
---

# Vector3

A Vector3 is a position on the map, or a direction with a length. It has three numbers, `x`, `y`, and `z`. The x and y axes lie on the ground, and z is the height, all in game units.

A script makes one with `Vector3.Create`, and gets one from calls such as `unit:GetPosition()`. What it gets is a copy, so changing it moves nothing on the map.

```lua
local offset = enemy:GetPosition() - hero:GetPosition()
local direction, distance = Vector3.Normalize(offset)
local halfway = hero:GetPosition() + direction * (distance / 2)
```

None of this asks anything about the match, so in the words of the [Conventions](/docs/modding/bots/api/conventions#what-a-call-answers), every call here answers "always".

## Functions

The functions belong to the library `Vector3`, and are called with a dot.

<div align="center">
    | Call                                                             | What It Returns |
    |:-----------------------------------------------------------------|:----|
    | `Vector3.Create([x, y, z])`                                      | a new vector; a number which is left out is 0 |
    | `Vector3.Distance(from, to)`                                     | the distance between two positions |
    | `Vector3.Distance2D(from, to)`                                   | the distance on the ground, without the height; the right one for nearly every range in the game |
    | `Vector3.DistanceSq(from, to)`, `Vector3.Distance2DSq(from, to)` | the square of the same two distances, which is faster to compute and enough for comparing |
    | `Vector3.Length(vector)`, `Vector3.LengthSq(vector)`             | the length, and the square of the length |
    | `Vector3.Normalize(vector)`                                      | a new vector of the length 1 in the same direction, and as a second value the length which the old one had |
    | `Vector3.Dot(first, second)`                                     | the dot product, a number |
    | `Vector3.Cross(first, second)`                                   | the cross product, a vector |
    | `Vector3.Project(onto, vector)`                                  | the part of the second vector which points in the direction of the first one, as a vector |
</div>

## Operators And Fields

<div align="center">
    | Operation                                     | What It Does |
    |:----------------------------------------------|:----|
    | `vector.x`, `vector.y`, `vector.z`            | reads or writes one of the numbers; `r`, `g`, and `b` are other names for the same three |
    | `first + second`, `first - second`, `-vector` | adds, subtracts, or turns round |
    | `vector * number`, `number * vector`          | changes the length |
    | `first * second`                              | multiplies x with x, y with y, and z with z; for the dot product, use `Vector3.Dot` |
    | `vector / number`                             | divides the length |
    | `number / vector`                             | the same as `vector / number`, so not what it looks like |
    | `first == second`                             | whether the two are equal, up to a tiny difference in each number |
    | `tostring(vector)`                            | the three numbers as a text |
    | `vector:AddAssign(other)`                     | adds the other vector to this one, without making a new vector; do not use what it returns, which is not a proper vector |
</div>

Only the first letter of a field's name counts, and a name which means nothing reads as 0 instead of raising an error. A mistake in writing `vector.length` therefore goes unnoticed.
