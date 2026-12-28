# radiology.lua

`shared/radiology.lua` holds `Config.Radiology`.

| Option | Default | Description |
| --- | --- | --- |
| `Interaction` | `'Open Radiology'` | Label and icon for the radiology target. |
| `RequiredCallTypes` | `Assault`, `Injury` | Call types that enter the imaging queue after transport. |
| `UseAmbulanceStations` | `true` | Also adds a radiology target at each desk. |
| `TargetDistance` | `2.5` | Interaction distance. |
| `Rooms` | `{}` | Filled from the database at runtime. Leave empty and edit rooms with `/emsadmin`. |

## RoomTypes

| Type | Label | Opens radiology | Modality |
| --- | --- | --- | --- |
| `xray` | `'Open X-Ray Suite'` | `true` | `'xray'` |
| `mri` | `'Open MRI Suite'` | `true` | `'mri'` |
| `icu` | `'Open ICU Bay'` | `false` | `nil` |

## Modalities and ScanPayment

| ID | Label | Scan payment |
| --- | --- | --- |
| `xray` | X-Ray | `125` |
| `ct` | CT / CAT Scan | `175` |
| `mri` | MRI | `225` |
| `pet` | PET Scan | `250` |

Each modality has an `id`, `label`, `short` name, `description` and `icon`.

## CategoryModality

| Finding category | Possible scans |
| --- | --- |
| `fracture` | `xray`, `ct`, `mri` |
| `foreign_body` | `xray`, `ct`, `pet` |
