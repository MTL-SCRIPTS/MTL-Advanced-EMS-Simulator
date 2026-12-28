# locations.lua

`shared/locations.lua` holds settings for each NPC call type: `Medical Emergency`, `Overdose`, `Injury` and `Assault`.

## Config.EmergencyBlips

Blip shown on an NPC patient.

| Call type | Sprite | Color | Scale |
| --- | --- | --- | --- |
| `Medical Emergency` | `480` | `3` | `0.8` |
| `Overdose` | `480` | `1` | `0.8` |
| `Injury` | `480` | `2` | `0.8` |
| `Assault` | `480` | `2` | `0.8` |

## Config.NPCHealPercent

Items medics can use to treat NPC patients. The value is the health restored, and the treatment payout is twice that value.

| Items | Default |
| --- | --- |
| `medbag`, `medkit`, `firstaidkit`, `painkillers`, `ifak`, `forceps`, `pliers`, `suture`, `splint`, `icepack`, `traumakit`, `burncream` | `100` each |

Of these, only `splint` is included in the install items. Add the medical items your server uses so medics can treat NPC patients with them.

This table replaces the `Config.NPCHealPercent` in `shared/config.lua`.

## Config.TreatmentRequirements

The item recorded as required for each call type. Each call type is listed several times, so only the last entry applies.

| Call type | Default |
| --- | --- |
| `Medical Emergency` | `"burncream"` |
| `Overdose` | `"burncream"` |
| `Injury` | `"burncream"` |
| `Assault` | `"burncream"` |

## Config.RequiresXray

| Call type | Default | Description |
| --- | --- | --- |
| `Injury` | `true` | Scripted patients need sedation and hospital imaging. |
| `Assault` | `true` | Scripted patients need sedation and hospital imaging. |

## Config.EmergencyLocations

Sample call spots for each call type. At startup this is replaced by the call spots saved in the database. Manage call spots with `/emsadmin`.
