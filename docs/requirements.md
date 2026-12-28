# Requirements

## Required

| Resource | Purpose |
| --- | --- |
| [ox_lib](https://github.com/overextended/ox_lib) | Shared library |
| [oxmysql](https://github.com/overextended/oxmysql) | Database access |
| [PolyZone](https://github.com/mkafrin/PolyZone) | Required by MTL-Bridge |
| MTL-Bridge | Connects the EMS job to your framework and other scripts |

## Framework

QBCore, Qbox or ESX, configured in `MTL-Bridge/shared/config.lua`.

## Inventory and target

You need an inventory for the medical items and a target system for desks, patients and hospital rooms. Set both in `MTL-Bridge/shared/config.lua`.

## Other death systems

Stop other ambulance death scripts, such as `wasabi_ambulance_v2` or the death handling in `qb-ambulancejob`, so they do not conflict with this resource.

## Optional

- MTL-Advanced-Tablet for CAD calls and the EMS Crew tab.
- envi-medic and envi-bridge for an NPC ambulance on the death screen.
- An external dispatch script connected through MTL-Bridge.

See [Integrations](integrations.md).
