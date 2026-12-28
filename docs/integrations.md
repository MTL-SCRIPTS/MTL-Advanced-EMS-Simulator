# Integrations

## MTL-Bridge

All framework and third-party connections go through MTL-Bridge. Set these in `MTL-Bridge/shared/config.lua`:

| Bridge option | Used by the EMS job for |
| --- | --- |
| `Config.Framework` | Players, jobs, grades and money |
| `Config.AmbulanceScript` | Set to `"MTL-Advanced-EMS-Simulator"` or `"auto"` |
| `Config.Inventory` | Medical items and shop images |
| `Config.Target` | Desks, patients, shops and hospital rooms |
| `Config.DispatchSystem` | External dispatch alerts |
| `Config.Database` | Saving EMS data |
| `Config.Notifications`, `Config.DrawText`, `Config.ProgressBar` | Interface feedback |

## MTL-Advanced-Tablet

The tablet's EMS app lets medics create and manage crews, view the radiology queue and open radiology. Turn on `Config.Dispatch.External.Tablet` to send EMS calls to the tablet.

## External dispatch

Turn on `Config.Dispatch.External.Bridge` to forward player distress calls to the dispatch script set in MTL-Bridge, such as ps-dispatch, qs-dispatch or cd_dispatch.

## envi-medic

Local EMS lets downed players call an NPC ambulance through envi-medic. It is enabled by default in `Config.LocalEMS` and only appears when envi-medic is running.

### Revive support

In `envi-medic/shared/config.lua`, add this at the top of the thread that sets `reviveEvent`:

```lua
if GetResourceState('MTL-Advanced-EMS-Simulator') == 'started' then
    reviveEvent = 'MTL-Advanced-EMS-Simulator:client:Revive'
    return
end
```

To use only the death screen key, set `Config.CommandsDisabled = true` in envi-medic.

### Death check

Add this to the bottom of `envi-bridge/overrides/client.lua`:

```lua
if not resource.missing('MTL-Advanced-EMS-Simulator') then
    Bridge.Debug('Overrides', 'MTL-Advanced-EMS-Simulator', resource.version('MTL-Advanced-EMS-Simulator'))
    Framework.Override('IsPlayerDead', function()
        local okDead, dead = pcall(function()
            return exports['MTL-Advanced-EMS-Simulator']:IsDead()
        end)
        local okLast, last = pcall(function()
            return exports['MTL-Advanced-EMS-Simulator']:InLaststand()
        end)
        return (okDead and dead) or (okLast and last) or false
    end)
end
```

Add this to the bottom of `envi-bridge/overrides/server.lua`:

```lua
if not resource.missing('MTL-Advanced-EMS-Simulator') then
    Bridge.Debug('Overrides', 'MTL-Advanced-EMS-Simulator', resource.version('MTL-Advanced-EMS-Simulator'))
    Framework.Override('IsPlayerDead', function(source)
        local ply = Player(source)
        if not ply then return false end
        local st = ply.state
        return (st.isDead == true) or (st.inLaststand == true)
    end)
end
```

## txAdmin

Healing a player from the txAdmin menu also clears their death or laststand state.

## Useful exports

### Server

```lua
exports['MTL-Advanced-EMS-Simulator']:IsOnDuty(source)
exports['MTL-Advanced-EMS-Simulator']:GetOnDutyEmsSources()
exports['MTL-Advanced-EMS-Simulator']:AwardEmsXP(source, 'Injury')
exports['MTL-Advanced-EMS-Simulator']:GetEmsFacilities()

local alert = exports['MTL-Advanced-EMS-Simulator']:CreateDispatchAlert({
    coords = { x = 0.0, y = 0.0, z = 0.0 },
    patientName = 'John Doe',
    emergencyType = 'Medical Emergency',
    message = 'Medical assistance required',
    priority = 'high',
})
exports['MTL-Advanced-EMS-Simulator']:ClearDispatchAlert(alert.id)
```

### Client

Client exports are available shortly after the player loads in.

```lua
exports['MTL-Advanced-EMS-Simulator']:IsDead()
exports['MTL-Advanced-EMS-Simulator']:InLaststand()
exports['MTL-Advanced-EMS-Simulator']:IsOnDuty()
exports['MTL-Advanced-EMS-Simulator']:GetInjuredParts()
exports['MTL-Advanced-EMS-Simulator']:ClearPlayerInjuries()
exports['MTL-Advanced-EMS-Simulator']:UseMedicalItem('gauze')
```

### Events and state

| Name | Description |
| --- | --- |
| `MTL-Advanced-EMS-Simulator:client:Revive` | Client event that revives the player. |
| `MTL-Advanced-EMS-Simulator:client:adminHeal` | Client event that fully heals the player. |
| `Player(source).state.isDead` | `true` while the player is dead. |
| `Player(source).state.inLaststand` | `true` while the player is in laststand. |
