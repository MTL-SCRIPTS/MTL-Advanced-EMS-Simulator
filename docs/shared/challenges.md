# challenges.lua

`shared/challenges.lua` defines `Config.Challenges`, grouped into `daily`, `weekly` and `career`.

## Challenge fields

| Field | Description |
| --- | --- |
| `id` | Unique ID. |
| `title` | Name shown in the menu. |
| `description` | Text shown in the menu. |
| `difficulty` | `easy`, `medium`, `hard` or `legendary`. |
| `target` | Amount needed to complete the challenge. |
| `rewards` | `xp` and `money` reward values. |
| `type` | What the challenge counts. |

## Challenge types

| Type | Counts |
| --- | --- |
| `patients` | Treated patients. |
| `response_time` | Responses. |
| `earnings` | Money earned from completed calls. |
| `shift_time` | Shifts of at least 2 hours. |
| `level` | Player level. |
| `daily_streak` | Daily streak. |

## Default challenges

| Group | Challenge | Type | Target | XP | Money |
| --- | --- | --- | --- | --- | --- |
| daily | Daily Patient Care | `patients` | 5 | 50 | 500 |
| daily | Quick Response | `response_time` | 3 | 75 | 750 |
| daily | Complete Shift | `shift_time` | 5 | 100 | 1000 |
| weekly | Weekly Patient Master | `patients` | 25 | 200 | 2000 |
| weekly | Weekly Earnings Goal | `earnings` | 10000 | 300 | 3000 |
| weekly | Perfect Week | `daily_streak` | 7 | 500 | 5000 |
| career | Career Medic | `patients` | 100 | 1000 | 10000 |
| career | Financial Success | `earnings` | 50000 | 1500 | 15000 |
| career | Reach Level 10 | `level` | 10 | 2000 | 20000 |
| career | Medical Legend | `patients` | 500 | 5000 | 50000 |

Progress is stored per player. New challenge IDs are only picked up for players who do not have saved challenge data yet.
