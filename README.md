# MTL-Advanced-EMS-Simulator

## Overview

MTL Advanced EMS Simulator is a full medical job and death system for QBCore, Qbox and ESX. Medics clock in at hospital desks, respond to downed players and injured civilians, treat wounds and build a career. Staff place hospitals, rooms and supply shops in-game.

Everything talks through **MTL-Bridge** (framework, inventory, target and dispatch) and can pair with **MTL-Advanced-Tablet** for CAD calls and crews.

**Version:** 1.0.0 (see `fxmanifest.lua`)
**Depends on:** `MTL-Bridge`

## Key Features

| Area | What it does |
| --- | --- |
| Death and laststand | Laststand timer, death screen, distress calls and hospital respawn. |
| Injuries | Body-part damage with severity levels, limping and stumbling. |
| Treatment | 20 medical items that each treat specific wounds or conditions. |
| Hospital check-in | Civilians pay to treat injuries at the hospital desk. EMS can examine patients. |
| Dispatch | Built-in EMS dispatch board with alerts, toasts and GPS. |
| NPC patients | Injured street civilians and optional scripted calls with vitals and transport. |
| Radiology | X-Ray, CT, MRI and PET imaging cases at hospital rooms. |
| Supply shops | Medical supply shops placed at each hospital. |
| Career | Levels, rank promotions, certification exams, challenges and a leaderboard. |
| In-game setup | Staff create hospitals, desks, rooms, shops and call spots with `/emsadmin`. |

## Start order

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Advanced-EMS-Simulator
```

## Documentation

- [Requirements](docs/requirements.md)
- [Installation](docs/installation.md)
- [shared](docs/shared/README.md)
- [commands](docs/commands.md)
- [Integrations](docs/integrations.md)

## Support

Need help? Join the [MTL Scripts Discord](https://discord.gg/BDFhe54dpg).
