---
sidebar_position: 2
id: writing-a-bot
title: Writing A Bot
description: Writing A Bot
slug: ./writing-a-bot
---

# Writing A Bot

This page builds the smallest bot which plays a whole match, lets it play against a bot which ships with the game, and then explains the rules which every script lives by.

## What You Need

- a match server which is up to date, for example one which [COMPEL](/docs/utilities/compel) has set up
- [Git](https://git-scm.com/downloads) and [PowerShell 7](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell)
- a checkout of [BOTS](https://github.com/Project-KONGOR-Open-Source/BOTS), the repository with the scripts of the bots, and with the tools which play them

This creates the checkout, and goes into its folder:

```powershell
git clone https://github.com/Project-KONGOR-Open-Source/BOTS.git
cd BOTS
```

A bot needs two files: a definition and a root script. Both go into the checkout, and a tool copies them to the match server.

## The Definition

Create `source/bots/definitions/example.bot` in the checkout:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bot
    name="ExampleBot"
    description="bot_description_example"
    heroname="Hero_Frosty"
    rootlua="../heroes/example_main.lua"
    defaultplayername="ExampleBot"
    precachepath="/heroes/frosty/"
/>
```

<div align="center">
    | Attribute           | Purpose |
    |:-------------------:|:----|
    | `name`              | the bot's name, which must be unique; of two bots with the same name, the match server keeps the first and logs a warning about the second |
    | `heroname`          | the bot's hero, by its name in the game's files, which can differ from the one players know: `Hero_Frosty` is Glacius |
    | `rootlua`           | the bot's root script, as a path from the folder of the definition |
    | `teambotname`       | the name of the team brain's definition; without it, the team gets the one which `sv_defaultTeamBotName` names |
    | `description`       | the key of the bot's description in the string table `interface_bots_en.str`, which the game client shows |
    | `defaultplayername` | the name which the bot has as a player |
    | `precachepath`      | the folder of the hero, whose files are loaded in advance |
    | `unlisted`          | `true` keeps the bot out of the game client's menus |
</div>

## The Root Script

Create `source/bots/heroes/example_main.lua` in the checkout:

```lua
local object = getfenv(0).object

-- The Slots Of The Hero's Abilities, In The Order In Which The Bot Prefers To Learn Them
local abilitySlots = { 3, 0, 1, 2, 4 }

local startingItems = { 'Item_RunesOfTheBlight', 'Item_HealthPotion', 'Item_MinorTotem' }

local home = nil
local hasStartingItems = false
local nextDecisionTime = 0

local function LearnAbilities(hero)
    for _, slot in ipairs(abilitySlots) do
        local ability = hero:GetAbility(slot)

        if ability ~= nil and ability:CanLevelUp() then
            ability:LevelUp()
        end
    end
end

local function BuyStartingItems(hero)
    for _, itemName in ipairs(startingItems) do
        if #hero:FindItemInInventory(itemName) == 0 then
            hero:PurchaseRemaining(itemName)
        end
    end
end

local function ChooseDestination(hero)
    if hero:GetHealthPercent() < 0.4 then
        return home, 'Move'
    end

    return HoN.GetTeamBotBrain():GetFrontOfCreepWavePosition('middle'), 'Attack'
end

function object:onthink(variables)
    local hero = self:GetHeroUnit()

    if hero == nil or not hero:IsAlive() then
        return
    end

    -- In The First Frame, The Hero Stands Where It Entered The Map
    if home == nil then
        home = hero:GetPosition()
    end

    -- Without Access To The Stash, The Items Would Land In The Stash And Not In The Backpack
    if not hasStartingItems and hero:GetStashAccess() then
        hasStartingItems = true
        BuyStartingItems(hero)
    end

    if HoN.GetGameTime() < nextDecisionTime then
        return
    end

    -- A New Order Would Break Off A Swing Which Has Not Hit Yet
    if hero:GetAttackTiming().impactTime ~= nil then
        return
    end

    nextDecisionTime = HoN.GetGameTime() + 500

    LearnAbilities(hero)

    local destination, order = ChooseDestination(hero)
    self:OrderPosition(hero, order, destination)
end
```

The match server runs this file once when the bot is added, and then calls `onthink` in every frame. The bot buys its first items, and walks to the front of its team's creeps in the middle lane, or to the place where they appear while none of them is alive. It attacks what it meets on the way, learns an ability whenever it can, and walks home when it has lost most of its health. It is not a good player, but everything that a better one needs starts here:

- **`object`** is the bot brain. The match server hands it to the script, and calls the functions which the script puts into it.
- **`GetHeroUnit`** gives the bot's hero, which is where nearly every decision starts.
- **An order** is given through the bot brain, not through the unit. `OrderPosition` with `'Attack'` sends the hero to a position and has it attack every enemy which it meets on the way, while `'Move'` has it walk past them.
- **The bot decides at most twice in a second,** not in every frame, and not during a swing. Each order to a position replaces the one before it, and breaks off a swing which has not hit yet. [`GetAttackTiming`](/docs/modding/bots/api/unit#when-an-attack-hits) tells whether the hero swings.

## The First Match

Copy the scripts of the checkout to the match server, and then let the bot play two short matches against the Glacius which ships with the game. The match server's folder is the one which holds the `game` folder:

```powershell
# In The Context Of The Repository Root
pwsh ./scripts/Copy-Bots-To-Match-Server.ps1 -MatchServerPath <folder>
pwsh ./scripts/Play-Bot-Matches.ps1 -MatchServerPath <folder> -Legion 'ExampleBot' -Hellbourne 'GlaciusBot' -Matches 2 -MinuteLimit 10
```

The matches run without a window and many times faster than real time, so both together take a few minutes. Until then, the tool prints where its report goes, and one line for each match which is over. Windows may ask once whether the match server may use the network. The tool itself needs no network. At the end, the tool prints a summary, which begins with something along the lines of:

```
Bot Matches On "caldavar" With Normal Rules
The Bots Came From "KONGOR/extensions/bots", And From The Match Server's Own Files For Whatever Is Not There

Matches: 0 Finished, 0 Conceded, 0 Crashed, 0 Hung, 2 Unfinished
Script Errors: None
Crashed And Hung Matches Are Left Out Of All Figures Below, And Unfinished Ones Count For The Farm But Not For The Wins

First Line-Up, On Legion In Match 1: ExampleBot
    Each Bot For Each Minute Of The Whole Match: 1.08 Last Hits, 0 Denies, And 0 Neutral Creeps
```

This says that the match server played the scripts from your checkout, that they raised no errors, and that `ExampleBot` killed creeps, so it reached its lane and fought there. The matches are `Unfinished` because `-MinuteLimit` ended them. [Reading The Report](/docs/modding/bots/testing-bots#reading-the-report) explains the rest. If the summary counts script errors instead, [Errors](#errors) explains how to find them.

After each change in the checkout, run both commands again. When you are done, [take the copy away](/docs/modding/bots/testing-bots#trying-a-script).

## How Scripts Share One Lua State

All bot scripts of a match server, for both teams, run in one Lua 5.1 state. What this means for a script is easy to get wrong:

- **Global variables are shared.** A global which one bot sets is there for every other bot, those of the enemy team included, and it outlasts the match. Declare every variable `local`, or keep it in `object`.
- **`object` belongs to one bot.** It is a table, so the script can keep whatever it likes in it. The global with this name is only there while the script's file is being loaded, so read it into a local variable on the first line, as the example does. Every library file has to do the same.
- **Local variables belong to one bot too,** since the file runs again for each bot.
- **The game's own tables are shared.** This covers the libraries, such as `HoN`, and the metatables which [`HoN.GetMetatable`](/docs/modding/bots/api/hon#debugging-and-extending) returns. A function which a script adds to one of them is there for every script.

A bot could read what the bots of the enemy team know in this way. A fair bot does not. It keeps what it knows in its own `object`, or in the object of its team brain, which `HoN.GetTeamBotBrain()` returns.

### Loading Other Files

`runfile` runs another script, by its path from the root of the game's files:

```lua
local object = getfenv(0).object

object.helpers = {}

runfile '/bots/example/helpers.lua'
```

In the checkout, this file is `source/bots/example/helpers.lua`. It gets the same `object`, and hands its functions over by putting them into it:

```lua
local object = getfenv(0).object
local helpers = object.helpers

function helpers.IsHurt(hero)
    return hero:GetHealthPercent() < 0.4
end
```

Do not use `require` for this. It runs a file only once for as long as the match server runs, so the second bot would never get its functions. Neither of the two returns what the file returns.

### What Lua Offers

The standard functions and the `string`, `table`, `math`, and `coroutine` libraries are available. `io`, `os`, `debug`, and `package` are not. The game replaces `print` and `require` with [functions of its own](/docs/modding/bots/api/globals).

## Adding A Team Brain

The example uses the team brain which ships with the game. A bot which needs one of its own names it in its definition, so add `teambotname="ExampleTeam"` to the attributes in `example.bot`.

The team's definition is a `*.bot` file too, but it has no hero. Create `source/bots/teambot/example_team.bot`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bot
    name="ExampleTeam"
    rootlua="example_team.lua"
/>
```

Its script lies beside it, as `example_team.lua`, and works like a bot's. Its `object` is a [team brain](/docs/modding/bots/api/team-brain), with fewer calls and only one callback:

```lua
local object = getfenv(0).object

function object:onthink(variables)
    self.heroes = HoN.GetHeroes(self:GetTeam())
end
```

The team brain thinks before the bots of its team, so in the same frame each of them can read `HoN.GetTeamBotBrain().heroes`. When the bots of a team name different team brains, the team gets each of them, and every bot talks to its own.

Play [as before](#the-first-match) to try it. When the summary still counts no script errors, the team brain works, because without one the example bot raises an error whenever it looks for the front of the creeps.

## Errors

An error in a callback ends that call and nothing else. The match server logs it with the file and the line, and calls the script again in the next frame. A bot which stands still for a whole match has therefore most likely failed in the same line in every frame, and the log says where. With the tools of BOTS, the summary names the first error, and each match server's log is in the report's `servers` folder, under `match-<number>/server/logs`, in the file whose name begins with `Slave`.

A mistake which keeps a file from loading is logged in the same way. The bot joins the match all the same, but its callbacks are missing, so it never moves.

A `rootlua` which names no file keeps the bot out of the match, and the console prints `Unable to add` with the bot's name. `Play-Bot-Matches.ps1` then ends with an error which names the bot.

A call which gets the wrong kind of value raises an error, and the message names the kind which it expected. If a script hands its hero to `OrderAbility`, for example, this would print something along the lines of:

```
bad argument #1 to 'OrderAbility' (IEntityAbility expected, got userdata)
```

`IEntityAbility` is the type name of an ability. The [Conventions](/docs/modding/bots/api/conventions#the-objects) list the type names of all objects.

## Playing Fair

The API keeps a bot from asking what a player could not know, but it cannot keep a script from every advantage. A bot which is meant to play against people also follows these rules:

- it does not read the global variables or the objects of the other team's bots
- it does not compare the unique ID of an enemy in sight with those from `HoN.GetHeroes`, which would tell an illusion from its hero; [Unit](/docs/modding/bots/api/unit#which-hero-is-it) shows what to do instead
- it does not use [`Testing`](/docs/modding/bots/api/globals#testing), or console commands

## Reading A Script Again

On a match server of your own, a changed script does not need a new match. Copy it there, and type `ReloadBots` in the match server's console, which COMPEL's `console.sh` [reaches on Linux](/docs/utilities/compel#crashes-and-stopping). The command throws away every bot's `object` and runs its root script again, and `ReloadTeamBots` does the same for the team brains. Global variables stay as they are, and so does everything which `require` has loaded.

After that, a script starts from nothing in the middle of the match. The example then takes the place where its hero stands at that moment for its home, and buys again the starting items which the hero no longer has.

With the setting `host_dynamicResReload` on, the match server does this by itself when a definition or a root script changes on the disk. It does not notice a change in a library which the root script runs.
