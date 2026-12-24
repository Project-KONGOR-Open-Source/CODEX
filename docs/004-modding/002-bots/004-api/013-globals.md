---
sidebar_position: 13
id: globals
title: Globals
description: Bot Logic API Globals
slug: ./globals
---

# Globals

The game registers some functions without a library, and some small libraries which have nothing to do with bots. This page lists the ones which are of use in a bot's script. A script calls them by their name alone, such as `Echo('Hello')`, next to [what Lua itself offers](/docs/modding/bots/writing-a-bot#what-lua-offers).

They return the same to every script, whichever team it belongs to, so the tables on this page have no column "Answers".

## Loading And Running Scripts

<div align="center">
    | Call                  | What It Does |
    |:----------------------|:----|
    | `runfile(path)`       | runs a script file by its path from the root of the game's files; returns nothing, and prints a line if there is no such file |
    | `require(path)`       | the same, but only once for as long as the match server runs, whoever asks; see [Loading Other Files](/docs/modding/bots/writing-a-bot#loading-other-files) for why this is seldom right |
    | `newthread(function)` | runs a function as a thread, which can pause itself; returns a [thread](#threads) |
    | `yield()`             | pauses the thread until the match server's main loop comes round again; raises an error outside a thread |
    | `wait(time)`          | pauses the thread for this many milliseconds on the clock of `GetTime`; raises an error outside a thread |
</div>

### Threads

A thread runs until it first pauses, before `newthread` returns. An error in it is logged and ends the thread. What `newthread` returns has two calls:

<div align="center">
    | Call        | What It Does |
    |:------------|:----|
    | `IsValid()` | returns whether the thread has not come to its end yet |
    | `Kill()`    | ends the thread |
</div>

A thread goes on between the frames of the bots, so calls which depend on what a team sees have no team to go by. Do what a bot has to do in its `onthink`.

## Printing

<div align="center">
    | Call          | What It Does |
    |:--------------|:----|
    | `Echo(text)`  | prints a line in the match server's console and log |
    | `dprint(...)` | prints any number of values of any kind as a line, with a space between them |
    | `print(...)`  | prints texts and numbers without a space between them and without a line break at the end, unlike the `print` of Lua |
    | `Log(text)`   | does nothing, unless the game was built with logging |
</div>

## Numbers

<div align="center">
    | Call                                                                | What It Returns |
    |:--------------------------------------------------------------------|:----|
    | `Round(number)`                                                     | the nearest whole number |
    | `Saturate(number)`                                                  | the number, but not less than 0 and not more than 1 |
    | `AtoN(text)`                                                        | the number which the text contains |
    | `AtoB(text)`                                                        | the boolean which the text contains |
    | `FtoA(number[, precision, width, flags])`                           | the number as a text, with this many decimal places and at least this many characters; `flags` is a text of `+`, which shows the sign of a positive number, `_`, which leaves a space for it, `0`, which fills up with zeros, and `,`, which groups the thousands |
    | `FtoA2(number, minimum, maximum[, width])`                          | the number as a text, with at least and at most this many decimal places; do not give it a fifth argument, which it does not read |
    | `ToPercent(share[, ignored, precision])`                            | a share from 0 to 1 as a text in per cent; the second argument does nothing, and the third is the number of decimal places |
    | `PreciseIntAdd(first, second)`, `PreciseIntSubtract(first, second)` | the sum and the difference of two whole numbers of 32 bits |
</div>

## Texts

<div align="center">
    | Call                        | What It Returns |
    |:----------------------------|:----|
    | `Explode(separator, text)`  | a list with the parts of the text between the separators |
    | `FormatTime(time)`          | milliseconds as minutes and seconds, such as `1:05`; hours are counted as minutes |
    | `FormatStringNewline(text)` | the text, with a line break in the place of each `\n` which is written out in it |
</div>

## Clocks And Dates

These clocks are those of the computer. For everything in a match, use the [clocks of the match](/docs/modding/bots/api/hon#time), which stop when the match is paused, and which keep their pace when the match server plays faster than real time.

<div align="center">
    | Call                                      | What It Returns |
    |:------------------------------------------|:----|
    | `GetTime()`                               | the time since the match server started, in milliseconds; goes on while the match is paused, and goes faster with `host_timeScale` |
    | `GetDateStrings()`                        | the year, the month, and the day of today, as three texts |
    | `FormatDateTime(time, format[, isLocal])` | a time in seconds since 1970 as a text, in a format such as `%Y-%m-%d`; with `true`, in the time zone of the computer |
    | `MysqlDateToUnixTimestamp(text)`          | the seconds since 1970 for a time such as `2015/04/26 00:00:00`, read in the time zone of the computer |
    | `GetLocalServerTime()`                    | the time since the match server started, in seconds, plus the offset below |
    | `SetLocalServerTimeOffset(time)`          | nothing; sets the offset so that `GetLocalServerTime` begins at this time in seconds since 1970, and only its first call counts |
</div>

## Heroes

These calls look up what the hero database of the game says about a hero. `name` is the hero's name, such as `Hero_Frosty`.

<div align="center">
    | Call                                                           | What It Returns |
    |:---------------------------------------------------------------|:----|
    | `GetHeroInfo(name)`                                            | a table about the hero, as described below; nothing for an unknown name |
    | `GetHeroAttributes(names)`                                     | a table with a list for each attribute, such as `category`, `difficulty`, `primattribute`, `attacktype`, and the ratings below, in the order of the names in the argument; `n` or -1 for an unknown name |
    | `GetHeroPathFromDB(name)`                                      | the folder of the hero in the game's files; an empty text for an unknown name |
    | `GetHeroDisplayNameFromDB(name)`                               | the name which players see; an empty text for an unknown name |
    | `GetHeroIconFromDB(name)`, `GetAvatarIconFromDB(name, avatar)` | the path of the hero's icon, or of the one of an avatar |
    | `GetHeroAvatarCodeForPath(path)`                               | the code of the hero or the avatar which has this folder, such as `Hero_Frosty.Hero` for `/heroes/frosty`; write the folder without a slash at the end |
    | `GetExtraHeroCodes(codes)`                                     | a list with the codes of all the heroes which are not in the list of the argument; the codes have `Hero_` twice here, as in `Hero_Hero_Frosty.Hero`, in both lists |
    | `GetExtraAvatarCodes(codes)`                                   | the same for avatars, whose codes have `aa.` before them in both lists |
</div>

The table of `GetHeroInfo` has these fields:

- `attackType` is `R` or `M`, for ranged or melee, and `primAttr` is `S`, `A`, or `I`, for strength, agility, or intelligence.
- `strength`, `agility`, `intelligence`, and the same three with `PerLevel` after them are the hero's attributes.
- `attackRange`, `attackDamageMin`, `attackDamagemax`, `attackCooldown`, `armor`, `magicArmor`, and `moveSpeed` are the values of a hero without items. `attackDamagemax` really is written like this.
- `carryrating`, `supportrating`, `gankerrating`, `initiatorrating`, `pusherrating`, `junglerating`, `solorating`, `meleerating`, and `rangedrating` say how well the hero fits a role.
- `role`, `categoryKey`, `difficulty`, `iconPath`, and `displayName` are for the hero's page in the game client. `displayName` is a key, and not the name itself.
- `abilities` is a list with a table for each of the four abilities: `slot`, `name`, `iconPath`, `maxLevel`, `manaCost`, `range`, `targetRadius`, `auraRange`, `cd` for the cooldown in seconds, `passitive`, which really is written like this, for whether it is passive, `description`, `param1`, and `param2`.

The attributes, the values without items, and the values of the abilities from `manaCost` to `cd` are texts. A 0 is an empty text, so turn them into numbers with `tonumber(value) or 0`. `passitive` is the text `true` or `false`, so compare it with `'true'`.

## Settings

`Cvar` reads and changes the settings of the match server, which its console and its configuration files use as well.

<div align="center">
    | Call                                                    | What It Does |
    |:--------------------------------------------------------|:----|
    | `Cvar.GetCvar(name)`                                    | returns the setting with this name, or `nil` |
    | `Cvar.CreateCvar(name, type, value)`                    | creates a setting |
    | `GetString()`, `GetNumber()`, `GetBoolean()`            | return the value of a setting as a text, a number, or a boolean |
    | `Set(value)`, `Reset()`                                 | change the value, or set it back to the one which it had at the start |
    | `SetSave(save)`, `SetCloudSave(save)`, `GetCloudSave()` | say whether the game client keeps the setting, or keeps it with the player's account; of no use on a match server |
</div>

The settings are those of the whole match server, so a bot which changes one changes the match for everybody. Leave that to your own settings, whose names nobody else uses.

## Keeping Something From Match To Match

`Database` keeps a table in a file in the match server's folder of user files. A script reads and writes its fields like those of a table. Its values can be texts, numbers, booleans, and tables.

```lua
-- While The Script's File Loads, Which Is Once For Each Bot And After Each "ReloadBots"
local memory = Database.New('example_bot.ldb')

memory.loads = (memory.loads or 0) + 1
memory:Flush()
```

<div align="center">
    | Call                             | What It Does |
    |:---------------------------------|:----|
    | `Database.New(filename)`         | returns the table of this file, and creates the file if there is none; the same file always gives the same table |
    | `Database.NewReadOnly(filename)` | returns the table of a file among the game's own files, which cannot be changed |
    | `GetFilename()`                  | returns the path of the file |
    | `Flush()`                        | writes the table to the file at once, instead of at some later time |
</div>

A change inside a table which the database holds is not noticed. Assign this table again before `Flush()`, as in `memory.wins = memory.wins`. `pairs` and `ipairs` do not work on the database itself.

## Measuring Speed

<div align="center">
    | Call                                  | What It Does |
    |:--------------------------------------|:----|
    | `StartProfile(name)`, `StopProfile()` | measure the time between the two calls for the game's own profiler; do nothing unless the setting `lua_enableProfiling` is on |
</div>

## Testing

`Testing` is a library for tests of the game only. It creates units, moves them, changes gold and time, and shows what nobody in the match could know. The rules of the match and of this API do not hold for it, so a bot which plays a match never uses it.

## What To Leave Alone

The Lua state of a match server also holds functions which are there for the game client and its interface. They do nothing useful on a match server, and some of them can crash it:

- the libraries `Client`, `Input`, `UIManager`, and `AlienFX`, and the objects of the interface, which are widgets, forms, and triggers
- the functions for the chat, friends, groups, and ranked play, and for the account of a player
- the functions for sound, music, video, the screen, key bindings, the clipboard, and typing in other scripts
- `Translate`, which returns an empty text, because a match server does not load the texts of the interface
- the functions for the hero previews of the interface, such as `GetHeroPreviewDataFromDB`
- `GetInventoryStartBackpack` and the other functions whose names begin with `GetInventory`, which return the numbers by which the engine knows the places for items and abilities, and not the ones which the calls of a [unit](/docs/modding/bots/api/unit#items) take

Three functions act on the match server itself: `Cmd(command)` runs a console command, `Exec(name)` runs a console script, and `quit()` ends the match server at once. They are useful in a test. A bot which plays against people does not use them.
