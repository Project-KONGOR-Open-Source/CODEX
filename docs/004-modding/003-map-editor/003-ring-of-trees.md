---
sidebar_position: 3
id: ring-of-trees
title: "Example: A Ring Of Trees"
description: A Ring Of Trees
slug: ./ring-of-trees
---

# Example: A Ring Of Trees

This example plants a ring of trees in the middle of Caldavar, from a script, while you watch. It reads the height of the ground, writes a change list, tries it, applies it, undoes it and makes it again, takes a picture, and saves the map under a new name.

![A ring of eight trees across the river in the middle of Caldavar](./003-ring-of-trees.png)

## Running It

1. Install [PowerShell 7](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell).
2. [Open the map editor](/docs/modding/map-editor/overview#opening-the-map-editor) with its control plane on. The script loads Caldavar in place of the open map, so save your work first.
3. Save the script below as `ring-of-trees.ps1`, put the window of the map editor where you can see it, and run the script:

```powershell
# In The Context Of The Game Client's Directory
pwsh <script-directory>/ring-of-trees.ps1
```

## The Script

```powershell title="ring-of-trees.ps1"
$ErrorActionPreference = 'Stop'

Import-Module ./tools/Control-Plane.psm1

$centreX = 8000
$centreY = 8000
$radius  = 500
$trees   = 8
$model   = '/world/props/trees/reborn_tree_2/model.mdf'

# The Map Editor's User Directory, Which The Map Editor Itself Calls "~/"
$userDirectory = Join-Path $HOME $(if ($IsWindows) { 'HON' } else { '.HON' }) 'map-editor'

# Sends One Line To The Map Editor, Shows And Keeps Its Response, And Stops The Script If The Map Editor Refused
function Send-MapEditor([string] $Request)
{
    Write-Host "> $Request" -ForegroundColor Cyan

    $result = Invoke-ControlPlaneRequest -Connection $editor -Request $Request -TimeoutSeconds 300

    $script:response = @($result.Lines | Where-Object { $_ -like 'MapEdit:*' }) -join "`n"

    Write-Host $response

    if ($result.Status -ne 'ok') { throw "The Map Editor Refused: $Request" }
}

# Reads One Value Out Of The Last Response, Such As The One In height="0.0547"
function Read-Response([string] $Name)
{
    return [regex]::Match($response, "\b$Name=""([^""]*)""").Groups[1].Value
}

# 1. Connect To The Map Editor
$process = Get-ControlPlaneProcess -Name 'map-editor-*' | Select-Object -First 1

if ($null -eq $process) { throw 'No Map Editor With An Open Control Plane Is Running' }

$editor = Connect-ControlPlane -ProcessId $process.ProcessId

# 2. Open The Map, And Look At The Place
Send-MapEditor 'MapLogoClose'
Send-MapEditor 'MapLoad caldavar'
Send-MapEditor "MapLookAt $centreX $centreY 3000 -60"

# 3. Write The Change List, With A Check And A Tree For Each Place On The Ring
Send-MapEditor 'MapInfo'

# A Map Without Entities Has No Highest Index
$highest = Read-Response 'highestindex'
$index   = if ($highest -eq 'NULL') { 0 } else { [long] $highest + 1 }
$list    = @('// A Ring Of Trees Around The Middle Of The Map')

foreach ($tree in 0..($trees - 1))
{
    $angle = [Math]::Round(360 / $trees * $tree)
    $x     = [Math]::Round($centreX + $radius * [Math]::Cos($angle * [Math]::PI / 180))
    $y     = [Math]::Round($centreY + $radius * [Math]::Sin($angle * [Math]::PI / 180))

    Send-MapEditor "MapPointShow $x $y"

    $list += "MapExpectEntity $index absent"
    $list += "MapEntityCreate Prop_Tree $model $x $y $(Read-Response 'height') 0 0 $angle 3 $index"

    $index++
}

Set-Content -LiteralPath (Join-Path $userDirectory 'ring-of-trees.txt') -Value $list

# 4. Try The List, Which Leaves The Map As It Is
Send-MapEditor 'MapApplyEdits ~/ring-of-trees.txt check'

# 5. Apply It Slowly, With The Camera Following
Send-MapEditor 'set map_editPace 500; set map_editFollow true'
Send-MapEditor 'MapApplyEdits ~/ring-of-trees.txt'
Send-MapEditor 'set map_editPace 0; set map_editFollow false'

# 6. Undo The Whole Ring In One Step, And Make It Again
Send-MapEditor "MapLookAt $centreX $centreY 3000 -60"
Send-MapEditor 'UndoChange'
Start-Sleep -Seconds 2
Send-MapEditor 'RedoChange'

# 7. Take A Picture, And Save The Map Under A Name Of Its Own
Send-MapEditor "MapScreenshot ring-of-trees-$(Get-Date -Format 'yyyyMMddHHmmss').png"
Send-MapEditor 'MapSave ring_of_trees'

Disconnect-ControlPlane -Connection $editor
```

## What Happens

1. **Connect.** The script takes the first map editor which it finds, so have only one open.
2. **Open the map.** The logo goes away, Caldavar loads, and the camera looks down at the river in the middle of the map.
3. **Write the change list.** `MapInfo` gives the highest index on the map, so the numbers after it are free. On a map without entities it gives `NULL`, and the script starts at 0. `MapPointShow` gives the height of the ground at each place, because some of the trees stand in the river, which is lower. The result is a text file with two lines for each tree, along the lines of:

    ```
    // A Ring Of Trees Around The Middle Of The Map
    MapExpectEntity 6583 absent
    MapEntityCreate Prop_Tree /world/props/trees/reborn_tree_2/model.mdf 8500 8000 0.0000 0 0 0 3 6583
    MapExpectEntity 6584 absent
    MapEntityCreate Prop_Tree /world/props/trees/reborn_tree_2/model.mdf 8354 8354 0.0000 0 0 45 3 6584
    ```

    The first line of each pair checks that nothing has the index yet. If something does, the whole list stops, and no tree is planted.
4. **Try it.** With `check`, the map editor applies the list and takes it back again. Nothing changes, and the response counts what the list would do:

    ```
    MapEdit: ok MapApplyEdits ~/ring-of-trees.txt check edits="8" checks="8" history="0"
    ```

5. **Apply it.** With `map_editPace` at 500, the map editor waits half a second between the lines, and `map_editFollow` moves the camera to each tree. Without the two settings, the whole ring appears at once.
6. **Undo and redo.** All eight trees go at once and come back at once, because a change list is one step in the history.
7. **Take a picture, and save.** The responses name both files. Caldavar itself stays as it was, because the new map is saved as `map_ring_of_trees`. [Keeping Your Maps](/docs/modding/map-editor/overview#keeping-your-maps) explains the name, and where the map goes once it is finished.

## Making It Your Own

- **Another ring:** change the values at the top of the script. Every place on the ring has to lie on the map, and `MapInfo` prints how large the map is.
- **Another tree:** `MapList models /world/props/trees` lists the models of all trees.
- **Something other than a tree:** `MapList entitytypes` lists every type which `MapEntityCreate` can make. [Entities](/docs/modding/map-editor/api/entities) explains the arguments.
