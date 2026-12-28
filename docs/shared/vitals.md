# vitals.lua

`shared/vitals.lua` controls NPC patient vitals and X-ray cases.

## Config.Vitals

| Vital | Min | Max | Normal |
| --- | --- | --- | --- |
| `HeartRate` | `45` | `160` | `"60-100 BPM"` |
| `BloodPressure.Systolic` | `90` | `190` | |
| `BloodPressure.Diastolic` | `50` | `110` | |
| `Respiration` | `8` | `30` | `"12-20 RR"` |
| `Temperature` | `94.0` | `105.0` | `"98.6°F"` |

## Config.InjuryDescriptions

A list of patient descriptions for each call type: `Medical Emergency`, `Assault`, `Injury` and `Overdose`. One is picked at random for each patient.

## Config.Xray

| Option | Default | Description |
| --- | --- | --- |
| `RequiredCallTypes` | `Assault`, `Injury` | Call types that need sedation and hospital imaging. |
| `SedativeItem` | `"sedative"` | Item used to sedate a trauma patient. |
| `HospitalRadius` | `40.0` | Distance from a hospital that counts as being there. |
| `BonusPayment` | `175` | Extra pay for a completed X-ray case. |
| `Regions` | 15 body regions | Possible injury locations. |
| `Findings` | 8 per call type | Possible findings for `Assault` and `Injury`. |

Each finding has a `category` (`fracture` or `foreign_body`), a `label` and a `detail`. The category decides which scan types can be used in [radiology.lua](radiology.md).

`sedative` is not part of the install items. Add it to your inventory or change `SedativeItem` to an item you have.
