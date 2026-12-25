---
sidebar_position: 2
id: control-plane
title: Using The Control Plane
description: Using The Control Plane
slug: ./control-plane
---

# Using The Control Plane

The control plane is a local connection to the console of the map editor. A script or a program sends a line, the map editor runs it as if it had been typed into its console, and the script gets back exactly what the line printed, and whether it worked.

The game client, the model viewer, and the match servers have a control plane too, and it works in the same way there.

## Who Can Connect

- The control plane is open only when the map editor was started with `-controlplane`. WILLOWMAKER starts it that way.
- Only the user who started the map editor can connect, and only from the same computer. Nothing listens on the network.
- Every other program which runs as the same user can connect as well, and can do whatever the console can do.

## An Example In PowerShell

The game client comes with a module for [PowerShell 7](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell), `tools/Control-Plane.psm1`, which works on Windows and Linux.

This script opens Caldavar, plants a tree in the middle of it, makes the tree larger, and saves the map under a new name. It replaces the map which is open, so save your work first:

```powershell title="big-tree.ps1"
$ErrorActionPreference = 'Stop'

Import-Module ./tools/Control-Plane.psm1

# Sends One Line To The Map Editor, And Returns Its Response
function Send-MapEditor([string] $Request)
{
    $response = Invoke-ControlPlaneRequest -Connection $editor -Request $Request -TimeoutSeconds 300

    if ($response.Status -ne 'ok') { throw ($response.Lines -join "`n") }

    return $response.Lines | Where-Object { $_ -like 'MapEdit:*' }
}

# Connect To The First Map Editor Which Is Open
$process = Get-ControlPlaneProcess -Name 'map-editor-*' | Select-Object -First 1

if ($null -eq $process) { throw 'Open The Map Editor First' }

$editor = Connect-ControlPlane -ProcessId $process.ProcessId

# Open A Map, And Plant A Tree
Send-MapEditor 'MapLoad caldavar'
$created = Send-MapEditor 'MapEntityCreate Prop_Tree /world/props/trees/reborn_tree_2/model.mdf 8000 8000 ground 0 0 0 3'

# Read The Index Of The Tree From The Response, And Make The Tree Larger
$index = [regex]::Match($created, 'index="(\d+)"').Groups[1].Value
Send-MapEditor "MapEntityScale $index 5"

# Save The Map Under A Name Of Its Own
Send-MapEditor 'MapSave big_tree'

Disconnect-ControlPlane -Connection $editor
```

Run it while the map editor is open:

```powershell
# In The Context Of The Game Client's Directory
pwsh <script-directory>/big-tree.ps1
```

It would print something along the lines of:

```
MapEdit: ok MapLoad caldavar
MapEdit: ok MapEntityScale 1019 was="3.0000" now="5.0000" history="2"
MapEdit: ok MapSave big_tree name="map_big_tree" archive="<game-client-directory>/game/maps/map_big_tree.s2z"
```

A request is one line of the console. It can hold several commands with `;` between them, and any command of the console, not only the ones which start with `Map`.

## An Example In C#

This program does the same in C#. It needs no library, because it speaks [the protocol](#the-protocol) itself:

```csharp title="big-tree.cs"
using System.Net.Sockets;
using System.Runtime.InteropServices;
using System.Text.RegularExpressions;

// The Directory Where The Map Editor Opens Its Control Plane, Which On Linux Has The User's ID In Its Name
string directory = OperatingSystem.IsWindows()
    ? Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData), "HON", "control-plane")
    : $"/tmp/hon-{GetEffectiveUserID()}";

using Socket socket = Connect();
using NetworkStream stream = new(socket);
using StreamReader reader = new(stream);
using StreamWriter writer = new(stream) { AutoFlush = true, NewLine = "\n" };

// The Map Editor Sends A Greeting First
Console.WriteLine(reader.ReadLine());

// Open A Map, And Plant A Tree
Send("MapLoad caldavar");
string created = Send("MapEntityCreate Prop_Tree /world/props/trees/reborn_tree_2/model.mdf 8000 8000 ground 0 0 0 3");

// Read The Index Of The Tree From The Response, And Make The Tree Larger
string index = Regex.Match(created, "index=\"(\\d+)\"").Groups[1].Value;
Send($"MapEntityScale {index} 5");

// Save The Map Under A Name Of Its Own
Send("MapSave big_tree");

// Connects To The First Map Editor Which Is Open, And Skips A Socket Which A Crashed Map Editor Has Left Behind
Socket Connect()
{
    string[] paths = Directory.Exists(directory) ? Directory.GetFiles(directory, "map-editor-*.sock") : [];

    foreach (string path in paths)
    {
        Socket candidate = new(AddressFamily.Unix, SocketType.Stream, ProtocolType.Unspecified);

        try
        {
            candidate.Connect(new UnixDomainSocketEndPoint(path));

            return candidate;
        }

        catch (SocketException)
        {
            candidate.Dispose();
        }
    }

    throw new InvalidOperationException("Open The Map Editor First");
}

// Sends One Line To The Map Editor, And Returns Its Response
string Send(string request)
{
    writer.WriteLine(request);

    List<string> response = [];

    while (reader.ReadLine() is { } line)
    {
        // What The Request Printed
        if (line.StartsWith("| MapEdit:"))
        {
            Console.WriteLine(line[2..]);

            response.Add(line[2..]);
        }

        // The End Of The Response, Whose Third Word Is The Status
        if (line.StartsWith("end "))
        {
            return line.Split(' ')[2] is "ok" ? string.Join('\n', response) : throw new InvalidOperationException($"The Map Editor Refused: {request}");
        }
    }

    throw new IOException("The Map Editor Closed The Connection");
}

// Returns The ID Of The User Who Runs This Program, From The C Library Of Linux, Because .NET Has No Method For It; Windows Never Calls This
[DllImport("libc", EntryPoint = "geteuid")]
static extern uint GetEffectiveUserID();
```

With the .NET SDK, version 10 or later, the file runs as it is:

```powershell
dotnet run <script-directory>/big-tree.cs
```

## Responses

The PowerShell module returns a response as an object:

<div align="center">
    | Property               | What It Holds |
    |:----------------------:|:----|
    | `Status`               | how the request ended, in one word |
    | `Lines`                | every line which the request printed |
    | `Errors`, `Warnings`   | how many of the lines are errors, and how many are warnings |
    | `Commands`, `Failed`, `Unknown` | how many commands the request had, how many of them failed, and how many do not exist |
    | `Truncated`            | whether the response was too long, and was cut |
    | `Milliseconds`         | how long the request took |
</div>

<div align="center">
    | Status    | What It Means |
    |:---------:|:----|
    | `ok`      | every command ran, and none of them reported a failure |
    | `failed`  | a command reported a failure; for one which starts with `Map`, the line which starts with `MapEdit: error` explains why |
    | `unknown` | a command does not exist, which is usually a typing mistake |
    | `ending`  | the request closes the program, as `quit` does |
</div>

For the commands which start with `Map`, go by the status, and not by the number of errors. Loading a map prints errors about files which it does without, and still ends with `ok`.

### Slow Commands

`MapScreenshot` and `MapApplyEdits` respond only when they are done, which is when the picture is written, or when the last line of the change list has been applied. No other request runs until then. `Invoke-ControlPlaneRequest` stops waiting after a while, so give it enough time for a slow request with `-TimeoutSeconds`. A connection whose request ran out of time cannot be used again, so connect again after that.

### Long Responses

A response has a maximum length, and a longer one is cut. `Truncated` then says so, while the status is still right. The whole text is in `console.log` in the [user directory](#the-user-directory) of the map editor, once `FlushLogs` has written it there.

### Special Characters

The console gives some characters a meaning of their own:

- An argument with a space in it needs double quotes, as in `MapEntitySet 0 name "the old oak"`.
- A double quote inside an argument is written `\"`.
- A `\` before `\`, `$`, `{`, or `|` makes it an ordinary character.
- A word which starts with `//` is a comment, and so is everything after it.

## The User Directory

The map editor keeps its settings, its log, and its pictures in a directory of its own, which its commands call `~/`:

<div align="center">
    | System  | Directory |
    |:-------:|:----|
    | Windows | `HON\map-editor` in your user profile's directory |
    | Linux   | `.HON/map-editor` in your home directory |
</div>

A program puts a [change list](/docs/modding/map-editor/api/change-lists) there before it asks the map editor to apply it, and finds its pictures in the `screenshots` directory inside it.

## The Protocol

The control plane is a Unix domain socket, on Windows too, and what goes through it is plain text in UTF-8, so any language which can open such a socket can use it.

### Finding The Socket

<div align="center">
    | System  | Directory Of The Sockets |
    |:-------:|:----|
    | Windows | `HON\control-plane` in the local application data directory, `%LOCALAPPDATA%` |
    | Linux   | `/tmp/hon-<user-id>` |
</div>

The socket of a map editor is `map-editor-<process-id>.sock`. A program which crashed can leave its socket behind. Such a socket refuses connections, so try the next one.

### Requests And Responses

Each line ends with a line feed. The map editor sends a greeting first, and then responds to one request at a time:

```
hon-control-plane 1 map-editor-<process-id> <process-id>
```

Send a request as one line:

```
MapEntityScale 1019 5
```

The response starts with `begin`, has a `|` in front of each line which the request printed, and finishes with `end`:

```
begin 1 MapEntityScale 1019 5
| MapEdit: ok MapEntityScale 1019 was="3.0000" now="5.0000" history="3"
end 1 ok commands=1 unknown=0 failed=0 errors=0 warnings=0 lines=1 truncated=0 milliseconds=0
```

- The number after `begin` and `end` counts the requests of the connection.
- The word after the number in the `end` line is the status, with the same meaning as above.
- Read until the `end` line of your request before you send the next one.

Two special requests start with the byte `0x01`. The response to `recent <count>` holds the last lines of the console, and `follow` sends every line which the console prints from then on, with a `~` in front.
