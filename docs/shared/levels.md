# levels.lua

`shared/levels.lua` controls career levels and promotions.

## Config.Jobs

Each job has a `jobLabel` and a `RankProgression` table. The key is the job grade and the value is the level that unlocks it. Players are promoted automatically when they reach that level.

### ambulance

| Grade | Level |
| --- | --- |
| `0` | `1` |
| `1` | `3` |
| `2` | `4` |
| `3` | `15` |
| `4` | `20` |

### doctor

| Grade | Level |
| --- | --- |
| `0` | `1` |
| `1` | `5` |
| `2` | `10` |

## Config.levelSystem

Total XP needed for each of the 30 levels.

| Levels | XP |
| --- | --- |
| 1 to 14 | `1000` per level, up to `14000` |
| 15 to 22 | `16000` to `30000` |
| 23 to 29 | `35000` to `65000` |
| 30 | `100000` |

## Config.InjuryLevelBonusMultiplier

Multipliers for each call type and player level. All four call types use the same defaults.

| Multiplier | Default | Description |
| --- | --- | --- |
| `xp` | `5.0` | Multiplies `Config.BaseXPPerTreatment`. |
| `money` | `2.0` to `12.0` | Shown in the career view. |

Levels without an entry use the level 1 value.
