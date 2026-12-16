<div align="center">

# bxnde-aim

**Aim lock and silent aim for the players you choose — Discord IDs, ACEs or groups, set in game.**

![version](https://img.shields.io/badge/version-0.1.3-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Aim lock and silent aim for the players you choose (Discord IDs, ACEs, framework groups), with an in-game settings panel. Made for testing and staff use on your own server. No config file: everything is set in game and stored in the database.

## Features

- **Access rules**: Discord user IDs, ACE permissions, framework groups, plus the `bxnde-aim.use` ACE. Online player list on the panel with temporary give / take and "add to list" buttons.
- **Aim lock**: the camera pulls onto the target closest to the crosshair inside a circle. Aim point: head, neck, chest, pelvis or nearest. Strength (instant snap or smooth pull), movement prediction, only while aiming or always with a gun in hand.
- **Sticky lock**: once locked, the target is held until it dies, leaves a larger release circle or stays behind cover longer than the grace time. No more dropped targets.
- **Strong hold**: while locked, mouse / stick look input is blocked and camera shake + recoil kick are removed, so the camera stays on the target. The camera angle is set from the camera's own reference every frame, so it never overshoots or wobbles.
- **Silent aim**: shots hit the target inside its own circle without moving the camera. Hit chance, damage %, aim point, through walls option.
- **Targets**: players, NPCs, peds in vehicles, visible only, max distance. Custom filter hook.
- **FOV circle** overlay (React, follows the screen height), separate colours for idle, locked and silent aim. Live preview on the panel.
- Players switch it on/off with `/aim` and `/aim silent` (configurable name, optional default key in the GTA key bindings); their choice is remembered.
- In-game settings panel (`/aimconfig`) with live appearance preview and step-by-step tutorial.
- 15 languages.

## Requirements

- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge >= 0.16.0

## Installation

1. Put the `bxnde-aim` folder in your resources.
2. `server.cfg`:
   ```
   ensure oxmysql
   ensure bxnde-bridge
   ensure bxnde-aim
   ```
3. In game: `/aimconfig` → Access → add the Discord IDs.

No SQL import is needed, the `bxnde_aim_*` tables are created automatically.

## Commands

| Command | Description |
|---|---|
| `/aimconfig` | Settings panel (name configurable) |
| `/aim` | Aim lock on/off for players with access (name configurable) |
| `/aim silent` | Silent aim on/off |
| `bxnde-aim:resetperms` | Server console: resets the panel permission |

## Permissions

- Panel: by default anyone with the `command` ACE can open it; this can be changed on the panel. The `bxnde-aim.admin` ACE always has access.
- Aim: Discord IDs, ACEs and groups set on the Access page. The `bxnde-aim.use` ACE always gives the aim:
  ```
  add_ace group.admin bxnde-aim.use allow
  ```

## Customisation

`client/custom.lua` and `server/custom.lua` are not escrowed. Returning `false` from a `Can*` hook cancels the action.

| Hook | Side | Description |
|---|---|---|
| `Custom.CanUse(src)` | server | `false` denies the aim even if a rule allows it |
| `Custom.CanTarget(ped, isPlayer)` | client | `false` skips a ped (same job, safe zone...) |
| `Custom.CanToggle(kind, state)` | client | `false` blocks switching `'aim'` / `'silent'` |
| `Custom.OnToggle(kind, state)` | client | called after a switch |

## Server exports

```lua
exports['bxnde-aim']:GetSettings()                -- current settings
exports['bxnde-aim']:OpenSettings(source)         -- opens the panel (permission checked)
exports['bxnde-aim']:IsAllowed(source)            -- player has the aim
exports['bxnde-aim']:SetAllowed(source, state)    -- true / false until the player leaves, nil = back to the rules
exports['bxnde-aim']:GetAllowedPlayers()          -- server ids with the aim
exports['bxnde-aim']:RefreshAccess(source?)       -- re-check one player or everyone
```

## Client exports

```lua
exports['bxnde-aim']:IsOpen()                     -- a window of this resource is open
exports['bxnde-aim']:Close()                      -- closes it
exports['bxnde-aim']:IsAllowed()                  -- this player has the aim
exports['bxnde-aim']:IsAimActive()                -- aim lock switched on
exports['bxnde-aim']:IsSilentActive()             -- silent aim switched on
exports['bxnde-aim']:SetAimActive(state, quiet?)  -- switch aim lock
exports['bxnde-aim']:SetSilentActive(state, quiet?)
exports['bxnde-aim']:GetTarget()                  -- locked ped or false
```

## Events

Server (`AddEventHandler`):

```lua
AddEventHandler('bxnde-aim:server:settingsSaved', function(settings) end)
AddEventHandler('bxnde-aim:server:accessChanged', function(src, allowed, reason) end)  -- reason: discord|ace|group|grant
```

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-aim:client:menuOpened', function(view) end)
AddEventHandler('bxnde-aim:client:menuClosed', function(view) end)
AddEventHandler('bxnde-aim:client:refresh', function() end)                -- settings synced
AddEventHandler('bxnde-aim:client:accessChanged', function(allowed) end)
AddEventHandler('bxnde-aim:client:toggled', function(kind, state) end)     -- kind: aim|silent
AddEventHandler('bxnde-aim:client:targetChanged', function(ped) end)       -- ped or false
AddEventHandler('bxnde-aim:client:silentShot', function(ped) end)
```

## Update check

A few seconds after start the resource asks the bxnde store for its newest version and prints the answer in the server console (up to date, or the versions and changes you are missing with the download link). Only the resource name and the running version are sent. Turn it off for every bxnde resource with `set bxnde_versioncheck 0`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
