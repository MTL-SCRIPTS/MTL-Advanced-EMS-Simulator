# commands

## Player commands

| Command | Description |
| --- | --- |
| `/emsdispatch` | Opens or closes the EMS dispatch board. Rename it with `Config.Dispatch.Command`. |
| `/heal [playerId]` | Fully heals a player and clears death or laststand. Leave out `playerId` to heal yourself. |
| `/revive [playerId]` | Revives a player. Leave out `playerId` to revive yourself. |
| `/killme` | Kills your own character. |
| `/testlevels` | Refreshes your career level data. |

`/heal` and `/revive` can also be run from the server console with a player ID. In this version they are available to every player.

## Staff commands

| Command | Description |
| --- | --- |
| `/emsadmin` | Opens the EMS admin panel for facilities, desks, rooms, shops and call spots. |
| `/emsplaceroom [label]` | Starts the placement preview and copies the chosen coordinates. |
| `/resetdailychallenges` | Reserved for resetting daily challenges. It currently only shows a confirmation message. |

If an admin has an EMS job, `/emsadmin` limits the job selection to that department.

## Staff access

Staff commands use the admin check in MTL-Bridge. Access is granted to:

- QBCore and Qbox players with the `admin` or `god` permission.
- ESX players in the `admin`, `superadmin` or `god` group.
- Players with the `command` ace permission.

## Keybinds

| Key | Action |
| --- | --- |
| `F10` | Opens or closes the EMS dispatch board. Players can rebind **Open EMS Dispatch Board** in their FiveM key settings. |
| `G` | Calls EMS while down. |
| `E` | Calls or cancels Local EMS while down, when envi-medic is running. |
| `R` | Hold for 5 seconds to respawn after the death timer ends. |

Change the dispatch key with `Config.Dispatch.Keybind` and the death keys with `Config.Death.Keys`.

## Placement controls

| Key | Action |
| --- | --- |
| `Q` / `E` or Left / Right arrows | Rotate the preview. |
| Up / Down arrows | Move the preview forward or back. |
| Page Up / Page Down | Raise or lower the preview. |
| Enter | Confirm the position. |
| Backspace or `X` | Cancel placement. |
