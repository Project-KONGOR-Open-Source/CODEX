---
sidebar_position: 12
id: bot-meta-data
title: Bot Meta Data
description: Bot Logic API Bot Meta Data
slug: ./bot-meta-data
---

# Bot Meta Data

`BotMetaData` is the library for the map data of bots: a net of places on a map, with the ways between them. A bot uses it to know where the lanes are, and to find a way which avoids something, such as an enemy tower. It is a global table, so every script can use it.

The data is in `*.botmetadata` files, each of which is called a layer. BOTS has them in its `metadata` folder. The data is the same for both teams and never changes during a match, so the tables on this page have no column "Answers".

```lua
-- Once, While The Script's File Loads
BotMetaData.RegisterLayer('/bots/metadata/caldavar.botmetadata')

-- In A Callback, Each Time Before The Layer Is Used
BotMetaData.SetActiveLayer('/bots/metadata/caldavar.botmetadata')
local node = BotMetaData.GetClosestNode(hero:GetPosition())
```

:::warning
    There is only one active layer for the whole match server, which the bots of both teams share. Set the layer which you need right before you use it, and do not count on it in the next frame.
:::

## Layers

<div align="center">
    | Call                               | What It Does |
    |:-----------------------------------|:----|
    | `BotMetaData.RegisterLayer(path)`  | loads a layer; returns nothing |
    | `BotMetaData.SetActiveLayer(path)` | makes a layer the one which all the other calls use; it has to be registered first |
</div>

## Places And Paths

<div align="center">
    | Call                                                        | What It Returns |
    |:------------------------------------------------------------|:----|
    | `BotMetaData.GetClosestNode(position)`                      | the node which is nearest to a position on the ground; `nil` without an active layer |
    | `BotMetaData.GetAllNodes()`                                 | a table with every node of the layer, under the nodes' indices, so use `pairs` |
    | `BotMetaData.FindPath(start, end[, getCost, getHeuristic])` | a list of nodes, from the one nearest to the start to the one nearest to the end, along the cheapest way; for no way nothing, with a warning |
    | `BotMetaData.GetClosestNodeOnPath(path, position)`          | the node of a path which is nearest to a position, and as a second value its place in the list; for an empty path nothing, with a warning |
</div>

### Changing The Cost Of A Way

Without further arguments, `FindPath` finds the shortest way. The function `getCost` can make parts of the net more expensive, or close them. It is called for each link which the search looks at:

```lua
local function GetCost(node, nextNode, link, cost)
    if nextNode:GetProperty('tower') then
        return cost + 5000
    end

    return cost
end

local path = BotMetaData.FindPath(hero:GetPosition(), destination, GetCost)
```

`cost` is the cost of the whole way up to `nextNode`, with the length of the link in game units already added. The function returns the cost to use instead. A negative number closes the link.

`getHeuristic` gets the same first three arguments, and as the fourth the straight distance from `nextNode` to the goal. It returns the number with which the search guesses the rest of the way. A guess which is too high makes the search faster, but the way which it finds may not be the cheapest one.

## Nodes And Links

A node is a place, and a link is the way from one node to another. Links only appear in the two functions above. Both have the same calls:

<div align="center">
    | Call                | What It Returns |
    |:--------------------|:----|
    | `GetPosition()`     | the position as a [Vector3](/docs/modding/bots/api/vector3); the middle of the way for a link |
    | `GetName()`         | the name, which can be empty |
    | `GetIndex()`        | the number of the node or the link in its layer |
    | `GetProperty(name)` | the value which the layer gives to this property, as a text, a number, or a boolean; nothing if it has none |
</div>

Which properties there are is up to the layer. Look into its file, which is XML. There is no call for the radius of a node, or for the links which leave it.
