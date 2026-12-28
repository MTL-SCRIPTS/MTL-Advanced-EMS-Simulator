# shops.lua

`shared/shops.lua` controls medical supply shops and the place types available in `/emsadmin`.

## Config.Shops

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Turns supply shops on or off. |
| `Account` | `'cash'` | `'cash'` or `'bank'`. |
| `InteractDistance` | `2.5` | Interaction distance. |
| `Label` | `'Medical Supply Shop'` | Target label. |
| `Icon` | `'fas fa-shopping-basket'` | Target icon. |
| `DefaultPed` | `'s_m_m_doctor_01'` | Ped used for shops. |
| `UseBridgeImages` | `true` | Loads item images through MTL-Bridge. |
| `DefaultBlip` | Sprite `51`, color `1` | Blip given to the sample shops created on first start. |
| `DefaultZone` | `2.4` by `2.4` | Default interaction zone size. |

Shop locations are placed in `/emsadmin`.

## Catalogs

`Catalogs` holds one or more item lists. Each shop picks a catalog in `/emsadmin`. The default catalog is `medical_general`.

Each item has `name`, `label`, `price`, `image` and `icon`.

| Item | Price | Item | Price |
| --- | --- | --- | --- |
| `gauze` | 15 | `spinal_board` | 120 |
| `pressure_bandage` | 35 | `medical_bag` | 200 |
| `tourniquet` | 45 | `iv_bag` | 80 |
| `trauma_dressing` | 55 | `oxygen_mask` | 45 |
| `burn_dressing` | 40 | `bag_valve` | 90 |
| `chest_seal` | 60 | `aed` | 350 |
| `splint` | 40 | `defibrillator` | 500 |
| `sling` | 25 | `epinephrine` | 75 |
| `pelvic_binder` | 70 | `naloxone` | 65 |
| `cervical_collar` | 50 | `pain_killers` | 20 |

## Config.FacilityPlaceTypes

| ID | Label | Pose |
| --- | --- | --- |
| `desk` | Menu desk / check-in | `stand` |
| `xray` | X-Ray suite | `lie` |
| `mri` | MRI suite | `lie` |
| `icu` | ICU / bed | `lie` |
| `shop` | Supply shop | `stand` |
| `call` | Call spawn spot | `stand` |

You can change the labels and icons. Keep the IDs, since the resource uses them to decide what each place does.

## Config.FacilityCallTypes

Call types offered when placing a call spot: `Medical Emergency`, `Overdose`, `Injury` and `Assault`.
