---
sidebar_position: 3
id: testing-bots
title: Testing Bots
description: Testing Bots
slug: ./testing-bots
---

# Testing Bots

Testing a bot has two stages, and each needs only a match server, and no game client:

1. try a changed script on a match server, and read what it logs
2. play many matches between two line-ups, much faster than real time, to see which one is better

The tools for both are in the [BOTS](https://github.com/Project-KONGOR-Open-Source/BOTS) repository. They need [PowerShell 7](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell).

## Trying A Script

Scripts in a match server's `KONGOR/extensions/bots` folder take the place of the released ones, as the [Overview](/docs/modding/bots/overview#where-your-own-scripts-go) explains. BOTS has a command which copies the scripts of a checkout there. The match server's folder is the one which holds the `game` folder:

```powershell
# In The Context Of The Repository Root
pwsh ./scripts/Copy-Bots-To-Match-Server.ps1 -MatchServerPath <folder>
```

:::warning
    The command deletes the `KONGOR/extensions/bots` folder which it created each time before it copies, and also with `-Remove`, so everything which you changed or added in that folder is lost. Keep your own scripts in the checkout, under `source/bots`, and change them only there.
:::

If the folder is there already and the command did not create it, the command changes nothing and ends with an error. Move the files from there to the same places under `source/bots`, and then delete the empty folder.

Copy again after each change in the checkout, and start a new match, or [read the scripts again](/docs/modding/bots/writing-a-bot#reading-a-script-again) in the one which is running. Take the copy away when you are done, because until then it hides the bots which the match server came with, newer ones included:

```powershell
# In The Context Of The Repository Root
pwsh ./scripts/Copy-Bots-To-Match-Server.ps1 -MatchServerPath <folder> -Remove
```

### Finding Mistakes

The match server logs an error in a script with the file and the line. The following helps with the mistakes which raise no error:

- `Echo('...')` prints a line in the match server's console and log.
- [`HoN.DrawDebugLine`](/docs/modding/bots/api/hon#debugging-and-extending) draws a line on the map for everybody whose game client has the setting `cg_drawDebugLines` on, as long as the match server has `sv_drawDebugLines` on.
- The setting `sv_botDebugVision` has most calls log a warning when they refuse to answer because the bot's team cannot see the unit.
- The setting `lua_warningsAsErrors` turns the warnings of the API's calls into errors, which also name the line of the script.
- The command `LuaFunctions` prints every call which the match server has registered. A word after it prints only the calls whose names contain it.

Type commands and settings in the match server's console, for example `set sv_botDebugVision true`. On Linux, COMPEL's `console.sh` [reaches it](/docs/utilities/compel#crashes-and-stopping). In the matches of [`Play-Bot-Matches.ps1`](#playing-many-matches), which show no console, a script can change a [setting](/docs/modding/bots/api/globals#settings) itself, for example with `Cvar.GetCvar('sv_botDebugVision'):Set('true')`.

### An Unattended Match

A match server can start a match by itself, fill it with bots, and let them play, with nobody at a client. Two settings control this:

- `sv_botAutoMatchDelay` is how long the match server waits after it has become free, in milliseconds. `-1` turns unattended matches off.
- `sv_botAutoMatchSettings` describes the match, as pairs of a name and a value with a colon between them, and with spaces between the pairs.

<div align="center">
    | Name                | Value |
    |:-------------------:|:----|
    | `map`               | the map to play, without which the match server ends |
    | `mode`              | the game mode; without it, the match has the map's default mode |
    | `casual`            | `true` for the Casual rules |
    | `bots1` and `bots2` | the line-ups of Legion and Hellbourne; if you give neither, both teams get the bots which the setting `sv_botAutoMatchBots` names |
    | `botdifficulty`     | the level of every bot whose entry has none, from 1 to 5 |
    | `allowduplicate`    | `true` lets a hero play more than once; without it, a bot whose hero is already in the match is left out without a message |
</div>

A line-up is a list of bot names with `|` between them. An `@` and a level after a name give that bot a level of its own. In the console, the value goes into double quotes:

```
set sv_botAutoMatchSettings "map:caldavar allowduplicate:true bots1:ExampleBot@3 bots2:GlaciusBot@1"
set sv_botAutoMatchDelay 2000
```

For a name without a definition, the match server prints a line in its console, and the match goes on without that bot.

In a bot match or a practice match, `AddBot 1 ExampleBot` in the match server's console adds a bot to a team, 1 for Legion or 2 for Hellbourne.

## Playing Many Matches

`Play-Bot-Matches.ps1` in BOTS plays any number of matches between two line-ups, several at once and [much faster than real time](#playing-faster-than-real-time), and writes a report:

```powershell
# In The Context Of The Repository Root
pwsh ./scripts/Play-Bot-Matches.ps1 -MatchServerPath <folder> -Legion 'GlaciusBot@3|MagmusBot@3' -Hellbourne 'GlaciusBot@1|MagmusBot@1' -Matches 20
```

A line-up is written as described [above](#an-unattended-match), with levels from 1 to 5. In this tool, a bot without a level plays at 1. The line-ups swap sides after every match, so play an even number of matches. Otherwise, one of them profits from the better side. Windows may ask once whether the match server may use the network. The tool itself needs no network.

To measure scripts of your own, copy them to the match server first, as [Trying A Script](#trying-a-script) describes, and change nothing there during a run, or the run ends with an error. Both line-ups play the same scripts, so a changed bot can meet the released one only under another name, with a definition and a hero script of its own.

<div align="center">
    | Parameter            | Purpose |
    |:--------------------:|:----|
    | `-Map` and `-Casual` | another map, and the Casual rules instead of the Normal ones |
    | `-Parallel`          | how many matches run at the same time, each of which keeps about one processor core busy, at a low priority, and needs its own share of memory; the default goes by the cores alone |
    | `-MinuteLimit`       | ends a match soon after this many minutes of the match; the default is long enough for a whole match, and a low limit is a quick way to look at the lanes only |
    | `-StartPort`         | the first of the ports which the match servers use, two for each match which runs at the same time; two runs at the same time need different ones |
    | `-ReportPath`        | the folder for the report, which must not exist yet; without it, a new one in the computer's temporary folder |
</div>

Stop a run with Ctrl+C, which ends its match servers too, and keeps the report of the matches which were over. If you close the window instead, the match servers go on unseen, and each ends by itself once it has run for some minutes longer than `-MinuteLimit` says, by the clock of the computer. A run in which no match could be counted ends with an error.

### Reading The Report

The report is written again after every match, so it can be read while the run goes on:

- **`Summary.txt`** says whether the bots came from `KONGOR/extensions/bots` or from the match server's own files, how many errors their scripts raised, and how often each line-up won, on each side and in all, with the 95% interval in which its true share of wins most likely lies. It also says how well the bots farmed, and which share of the lane creeps the bots killed or denied themselves, for each lane.
- **`Matches.csv`** has a row for each match. The result of a match which ended is `Finished`, or `Conceded` when a team gave up. Any other match counts as a win for neither side, and its result explains why: `Crashed` when the match server exited, `Hung` when it stopped writing to its logs, and `Unfinished` when the match reached the limit. `ScriptErrors` counts the errors which scripts raised, and `FirstScriptError` is the first, with the file and the line.
- **`Bots.csv`** has a row for each bot in each match. The columns which end in `InFirstTen` cover the first ten minutes of the match. `Gold` is empty for a match without a winner.
- **`Lanes.csv`** has a row for each team on each lane of each match. It says how many creeps of both teams died on the lane, and how many of them the bots of this team killed or denied. The other creeps were killed by creeps or towers, or by the enemy's bots.
- **`servers`** is a folder with everything which the match servers wrote, including the logs which explain why one of them failed.

Look at the script errors before the numbers. The first lines of `Summary.txt` say how many there were, and name the first one with its file and line. A script which raises an error in every frame still plays matches and still gets a result, but the result says nothing about the bot. The new brain logs each different error only once for each bot, so even a small number can stand for one in every frame.

## Playing Faster Than Real Time

`Play-Bot-Matches.ps1` sets everything in this section by itself. Read on if you want to know what it does, or to speed up an unattended match of your own.

A match of bots does not need to take as long as one of people. Three settings let a match server play faster:

<div align="center">
    | Setting                     | What It Does                                                                                                                                       | Its Limit |
    |:---------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------|:----|
    | `host_timeScale`            | multiplies the time which passes on the match server, so that at 20 the match server owes twenty seconds of the match for each second on the clock | it only sets a goal; a match server which cannot keep up drops the frames it still owes, and the match runs as fast as the processor allows |
    | `svr_maxFramesPerHostFrame` | about the most frames which the match server simulates in one round of its main loop; it drops the frames which it owes beyond that                | a low value caps the speed however high the time scale is |
    | `host_sleepMS`              | how long the match server sleeps in each round of its main loop, in milliseconds; at `0` it only gives way to other programs                       | without a sleep, a match server keeps a processor core busy even when it has nothing to do |
</div>

`host_timeScale` and `svr_maxFramesPerHostFrame` have an upper limit. The match server lowers any higher value to it.

The three work together. In each round of its main loop, the match server sleeps for `host_sleepMS`, measures how much time has passed since the round before, multiplies it by `host_timeScale`, and then simulates the frames which fit into that time. When it owes more than one frame above `svr_maxFramesPerHostFrame`, it keeps that many and drops the rest. A match server which plays as fast as it can keeps about one processor core busy, and from there on a higher time scale changes nothing. More matches in the same time then need more match servers side by side, not a higher number.

**The match itself stays the same.** Each frame covers the same length of game time at any speed, so a fast match plays out by the same steps as a slow one. A bot which goes by the [game's own clocks](/docs/modding/bots/api/hon#time) notices no difference.

:::warning
    Never change `svr_gameFPS` to make a match faster. It sets how much game time a frame covers, so it changes the game itself, and results from such a match say nothing about a real one.

    None of these settings belongs on a match server with real players. Their matches would run too fast to play, or skip.
:::

## Checking The New Brain

BOTS has checks for the [new brain](/docs/modding/bots/overview#the-scripts-which-ship-with-the-game). `Test-Bots.ps1` runs them inside short matches, and prints `PASS` or `FAIL` for each of them, with a reason for a `FAIL`:

```powershell
# In The Context Of The Repository Root
pwsh ./scripts/Test-Bots.ps1 -MatchServerPath <folder>
```

The tool copies the scripts to the match server by itself, and removes everything in `KONGOR/extensions/bots` at the end. Do not run it while `Play-Bot-Matches.ps1` uses the same match server, because that run would end with an error. If you copied scripts there before, copy them again afterwards. The readme of BOTS describes the other parameters, and how to write a check.

## What A Result Proves

**Few matches prove little.** A line-up which wins 7 of 10 matches may well be the weaker one, because two equal line-ups produce such a result quite often. This is why the report gives an interval and not only a share. As long as the interval of a line-up includes 50%, the matches have not shown which line-up is better. More matches make the interval narrower, but only slowly: half the width takes about four times the matches.

**Compare one change at a time.** Play the changed scripts against the same line-up, on the same map, under the same rules, and with the same number of matches as the scripts before the change.

**Bots against bots show an order, and not a strength.** A bot at level 4 which beats the same bot at level 3 in most matches shows that the levels are in the right order. It does not show how either does against people, who gank, bait, and learn a bot's habits. Only matches with people show that.
