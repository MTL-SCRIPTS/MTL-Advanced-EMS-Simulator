# Installation

## 1. Add the resource

Place the `MTL-Advanced-EMS-Simulator` folder in your server's `resources` folder. Keep the folder name unchanged.

## 2. Import the database

Use the folder that matches your framework:

| Framework | Folder |
| --- | --- |
| QBCore | `sql/QBCore/` |
| Qbox | `sql/QBOX/` |
| ESX | `sql/ESX/` |

| File | When to use it |
| --- | --- |
| `main.sql` | New installs. Creates the EMS tables. |
| `alter.sql` | Existing installs that need the newer tables. The QBCore version also adds the `citizenid` column to `mtl_med_levels`. |
| `refresh.sql` | Deletes all EMS tables. Only use it when you want a completely clean install, then run `main.sql` again. |

The `mtl_med_certifications` table is created automatically when the resource starts.

## 3. Add the medical items

Add the 20 medical items to your inventory. Use one of the options below.

### ox_inventory

Paste the contents of `install/ox_inventory/items.md` into the table returned by `ox_inventory/data/items.lua`.

Keep `consume = 0` and the `client.export` line. The EMS script removes the item after a successful treatment.

```lua
['tourniquet'] = {
    label = 'Tourniquet',
    weight = 100,
    stack = true,
    close = true,
    consume = 0,
    description = 'Severe bleeding from arms/legs; temporarily stops bleeding.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['medical_bag'] = {
    label = 'Medical Bag',
    weight = 2500,
    stack = false,
    close = true,
    consume = 0,
    description = 'Contains a variety of medical supplies.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['pressure_bandage'] = {
    label = 'Pressure Bandage',
    weight = 100,
    stack = true,
    close = true,
    consume = 0,
    description = 'Controls moderate bleeding.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['chest_seal'] = {
    label = 'Chest Seal',
    weight = 100,
    stack = true,
    close = true,
    consume = 0,
    description = 'For penetrating chest wounds.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['splint'] = {
    label = 'Splint',
    weight = 200,
    stack = true,
    close = true,
    consume = 0,
    description = 'For broken arms/legs; restricts movement.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['pelvic_binder'] = {
    label = 'Pelvic Binder',
    weight = 300,
    stack = true,
    close = true,
    consume = 0,
    description = 'For severe pelvic injuries.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['cervical_collar'] = {
    label = 'Cervical Collar',
    weight = 250,
    stack = true,
    close = true,
    consume = 0,
    description = 'Neck brace for suspected neck/spinal injuries.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['spinal_board'] = {
    label = 'Spinal Board',
    weight = 4000,
    stack = false,
    close = true,
    consume = 0,
    description = 'Immobilize patients with serious spinal injuries.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['sling'] = {
    label = 'Arm Sling',
    weight = 150,
    stack = true,
    close = true,
    consume = 0,
    description = 'For arm/shoulder injuries.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['burn_dressing'] = {
    label = 'Burn Dressing',
    weight = 100,
    stack = true,
    close = true,
    consume = 0,
    description = 'For burn victims.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['trauma_dressing'] = {
    label = 'Trauma Dressing',
    weight = 120,
    stack = true,
    close = true,
    consume = 0,
    description = 'Major wound dressing.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['gauze'] = {
    label = 'Gauze',
    weight = 50,
    stack = true,
    close = true,
    consume = 0,
    description = 'Basic wound treatment.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['iv_bag'] = {
    label = 'IV Bag',
    weight = 400,
    stack = true,
    close = true,
    consume = 0,
    description = 'Used on severely injured/unconscious patients.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['oxygen_mask'] = {
    label = 'Oxygen Mask',
    weight = 200,
    stack = true,
    close = true,
    consume = 0,
    description = 'Helps patients with breathing problems.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['bag_valve'] = {
    label = 'Bag Valve Mask',
    weight = 500,
    stack = true,
    close = true,
    consume = 0,
    description = 'For patients who aren\'t breathing adequately.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['aed'] = {
    label = 'AED',
    weight = 2500,
    stack = false,
    close = true,
    consume = 0,
    description = 'Automatic external defibrillator for cardiac arrest.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['defibrillator'] = {
    label = 'Defibrillator',
    weight = 3500,
    stack = false,
    close = true,
    consume = 0,
    description = 'Manual defibrillator for advanced EMS.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['epinephrine'] = {
    label = 'Epinephrine',
    weight = 50,
    stack = true,
    close = true,
    consume = 0,
    description = 'Adrenaline for critical situations.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['naloxone'] = {
    label = 'Naloxone',
    weight = 50,
    stack = true,
    close = true,
    consume = 0,
    description = 'Antidote for suspected opioid overdoses.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},

['pain_killers'] = {
    label = 'Pain Killers',
    weight = 50,
    stack = true,
    close = true,
    consume = 0,
    description = 'Temporarily reduces pain/injury effects.',
    client = {
        export = 'MTL-Advanced-EMS-Simulator.useMedicalItem',
    },
},
```

### QBCore and Qbox

Paste the contents of `install/QB&qbox/items.md` into `qb-core/shared/items.lua` or your qbx_core shared items. If your Qbox server uses ox_inventory, use the ox_inventory option instead.

```lua
["tourniquet"] = {
    name = "tourniquet",
    label = "Tourniquet",
    weight = 100,
    type = "item",
    image = "tourniquet.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Severe bleeding from arms/legs; temporarily stops bleeding.",
},

["medical_bag"] = {
    name = "medical_bag",
    label = "Medical Bag",
    weight = 2500,
    type = "item",
    image = "medbag.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Contains a variety of medical supplies.",
},

["pressure_bandage"] = {
    name = "pressure_bandage",
    label = "Pressure Bandage",
    weight = 100,
    type = "item",
    image = "pressure_bandage.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Controls moderate bleeding.",
},

["chest_seal"] = {
    name = "chest_seal",
    label = "Chest Seal",
    weight = 100,
    type = "item",
    image = "chest_seal.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "For penetrating chest wounds.",
},

["splint"] = {
    name = "splint",
    label = "Splint",
    weight = 200,
    type = "item",
    image = "splint.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "For broken arms/legs; restricts movement.",
},

["pelvic_binder"] = {
    name = "pelvic_binder",
    label = "Pelvic Binder",
    weight = 300,
    type = "item",
    image = "pelvic_binder.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "For severe pelvic injuries.",
},

["cervical_collar"] = {
    name = "cervical_collar",
    label = "Cervical Collar",
    weight = 250,
    type = "item",
    image = "cervical_collar.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Neck brace for suspected neck/spinal injuries.",
},

["spinal_board"] = {
    name = "spinal_board",
    label = "Spinal Board",
    weight = 4000,
    type = "item",
    image = "spinal_board.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Immobilize patients with serious spinal injuries.",
},

["sling"] = {
    name = "sling",
    label = "Arm Sling",
    weight = 150,
    type = "item",
    image = "sling.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "For arm/shoulder injuries.",
},

["burn_dressing"] = {
    name = "burn_dressing",
    label = "Burn Dressing",
    weight = 100,
    type = "item",
    image = "burn_dressing.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "For burn victims.",
},

["trauma_dressing"] = {
    name = "trauma_dressing",
    label = "Trauma Dressing",
    weight = 120,
    type = "item",
    image = "trauma_dressing.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Major wound dressing.",
},

["gauze"] = {
    name = "gauze",
    label = "Gauze",
    weight = 50,
    type = "item",
    image = "gauze.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Basic wound treatment.",
},

["iv_bag"] = {
    name = "iv_bag",
    label = "IV Bag",
    weight = 400,
    type = "item",
    image = "iv_bag.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Used on severely injured/unconscious patients.",
},

["oxygen_mask"] = {
    name = "oxygen_mask",
    label = "Oxygen Mask",
    weight = 200,
    type = "item",
    image = "oxygen_mask.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Helps patients with breathing problems.",
},

["bag_valve"] = {
    name = "bag_valve",
    label = "Bag Valve Mask",
    weight = 500,
    type = "item",
    image = "bag_valve.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "For patients who aren't breathing adequately.",
},

["aed"] = {
    name = "aed",
    label = "AED",
    weight = 2500,
    type = "item",
    image = "aed.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Automatic external defibrillator for cardiac arrest.",
},

["defibrillator"] = {
    name = "defibrillator",
    label = "Defibrillator",
    weight = 3500,
    type = "item",
    image = "defibrillator.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Manual defibrillator for advanced EMS.",
},

["epinephrine"] = {
    name = "epinephrine",
    label = "Epinephrine",
    weight = 50,
    type = "item",
    image = "epinephrine.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Adrenaline for critical situations.",
},

["naloxone"] = {
    name = "naloxone",
    label = "Naloxone",
    weight = 50,
    type = "item",
    image = "naloxone.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Antidote for suspected opioid overdoses.",
},

["pain_killers"] = {
    name = "pain_killers",
    label = "Pain Killers",
    weight = 50,
    type = "item",
    image = "pain_killers.png",
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = "Temporarily reduces pain/injury effects.",
},
```

### ESX

Run `install/esx/items.sql` on your database once.

```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
('tourniquet', 'Tourniquet', 100, 0, 1),
('medical_bag', 'Medical Bag', 2500, 0, 1),
('pressure_bandage', 'Pressure Bandage', 100, 0, 1),
('chest_seal', 'Chest Seal', 100, 0, 1),
('splint', 'Splint', 200, 0, 1),
('pelvic_binder', 'Pelvic Binder', 300, 0, 1),
('cervical_collar', 'Cervical Collar', 250, 0, 1),
('spinal_board', 'Spinal Board', 4000, 0, 1),
('sling', 'Arm Sling', 150, 0, 1),
('burn_dressing', 'Burn Dressing', 100, 0, 1),
('trauma_dressing', 'Trauma Dressing', 120, 0, 1),
('gauze', 'Gauze', 50, 0, 1),
('iv_bag', 'IV Bag', 400, 0, 1),
('oxygen_mask', 'Oxygen Mask', 200, 0, 1),
('bag_valve', 'Bag Valve Mask', 500, 0, 1),
('aed', 'AED', 2500, 0, 1),
('defibrillator', 'Defibrillator', 3500, 0, 1),
('epinephrine', 'Epinephrine', 50, 0, 1),
('naloxone', 'Naloxone', 50, 0, 1),
('pain_killers', 'Pain Killers', 50, 0, 1);
```

`install/qb&qbox.md` and `install/esx items.sql` contain the same item lists.

### Item images

Copy the PNGs from `install/images/` into your inventory's image folder:

| Inventory | Folder |
| --- | --- |
| ox_inventory | `ox_inventory/web/images/` |
| qb-inventory | `qb-inventory/html/images/` |
| qs-inventory and others | That inventory's `images` or `html/images` folder |

For ox_inventory, rename `medbag.png` to `medical_bag.png` or set `client.image = 'medbag.png'` on that item.

Shop cards use your inventory images through MTL-Bridge. You can also place fallback images in `html/images/`.

## 4. Start the resources

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Advanced-EMS-Simulator
```

If you use MTL-Advanced-Tablet, start it before the EMS simulator. If you use envi-medic:

```cfg
ensure MTL-Bridge
ensure envi-bridge
ensure MTL-Advanced-EMS-Simulator
ensure envi-medic
```

## 5. Configure

1. Set your medical jobs in `Config.AmbulanceJobs` in `shared/config.lua`. The defaults are `ambulance` and `doctor`.
2. Match those jobs in `Config.StaffBlips` and in `Config.Jobs` in `shared/levels.lua`.
3. Choose your dispatch setup in `Config.Dispatch`. Turn it off if you only want an external dispatch script.
4. Add the items medics carry to `Config.NPCHealPercent` in `shared/locations.lua` so they can treat NPC patients.
5. If you enable scripted NPC calls, set `Config.Xray.SedativeItem` in `shared/vitals.lua` to an item your server has.

## 6. Set up in-game

On first start, the resource creates two sample hospitals, Jewish General Medical and LakeShore Medical Center, with desks, rooms, supply shops and call spots.

1. Join as an admin and run `/emsadmin`.
2. Edit or replace the sample facilities to match your map.
3. Place desks, hospital rooms, supply shops and call spots, then save each facility.
4. Keep at least one hospital room. Players respawn at the nearest hospital room.

Medics open the EMS menu at a desk ped and start their shift from there.
