# config.lua

`shared/config.lua` holds the general EMS settings.

## Config.Death

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Turns the death system on or off. |
| `LastStandEnabled` | `true` | Puts players into laststand before they die. |
| `StayInVehicleOnDeath` | `true` | Keeps players seated if they are still in a vehicle after the death animation. |
| `DisableAllControls` | `true` | Disables most controls while down. Camera, chat, voice and the death keys stay available. |
| `DeathAnimMs` | `2800` | Time in ms for the fall or ragdoll before the death screen appears. |
| `ProtectDeathVehicles` | `true` | Keeps crash and occupied vehicles from disappearing. |
| `StayAtDeathCoords` | `true` | Holds the body where it fell until revived or escorted. |
| `DeathTime` | `300` | Seconds before a dead player can respawn. |
| `ReviveInterval` | `360` | Laststand bleed-out time in seconds. |
| `MinimumRevive` | `300` | When `PlayerEMS.AllowAnytime` is `false`, players in laststand can call EMS once this many seconds remain. |
| `LastStandHealth` | `150` | Health during laststand. |
| `BleedOutRate` | `0` | Health lost per second in laststand. `0` uses the timer only. |
| `BillCost` | `2000` | Bank charge when respawning at a hospital. |
| `HealAmounts` | table | Health restored by the legacy `bandage`, `painkillers` and `ifaks` use events. |

Players respawn at the nearest hospital room saved with `/emsadmin`.

### Keys

| Option | Default | Description |
| --- | --- | --- |
| `CallEMS` | `'G'` | Alerts online player EMS. |
| `LocalEMS` | `'E'` | Calls the envi-medic NPC ambulance. |
| `Respawn` | `'R'` | Hold for 5 seconds to respawn once the timer ends. |

Supported keys: `E`, `F`, `G`, `H`, `X`, `Y`, `U`, `Z`, `B`, `N`, `M`, `Q`, `R`, `T`, `K`, `L` and `1` to `5`. Use `''` to disable a key.

### Sound

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Plays death screen audio. |
| `Heartbeat` | `0.1` | Laststand heartbeat volume from 0.0 to 1.0. |
| `Flatline` | `0.01` | Death flatline volume from 0.0 to 1.0. |

### PlayerEMS

| Option | Default | Description |
| --- | --- | --- |
| `RequireFrameworkDuty` | `true` | Only alerts medics who are on duty in your framework. |
| `IncludeOnShift` | `true` | Also alerts players clocked in through this resource. |
| `AllowAnytime` | `true` | Lets players call EMS right away. |
| `Cooldown` | `45` | Seconds between distress calls. |
| `Blip` | table | Blip `sprite`, `color`, `scale`, `duration` in seconds and `setWaypoint`. |

## Config.LocalEMS

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Shows Local EMS when the resource below is running. |
| `Resource` | `'envi-medic'` | NPC ambulance resource. |
| `ShowOnLaststand` | `true` | Available during laststand. |
| `ShowOnDeath` | `true` | Available while dead. |
| `ButtonLabel` | `'Call Local EMS'` | Label to call Local EMS. |
| `CancelLabel` | `'Cancel Local EMS'` | Label to cancel Local EMS. |
| `Key` | `'E'` | Fallback key when `Config.Death.Keys.LocalEMS` is not set. |

## Config.Dispatch

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Turns the built-in dispatch board on or off. |
| `Command` | `'emsdispatch'` | Command that opens the board. |
| `Keybind` | `'F10'` | Default key that opens the board. |
| `RequireAmbulanceJob` | `true` | Only EMS jobs can open the board. |
| `RequireFrameworkDuty` | `false` | Requires framework on-duty status. |
| `RequireOnShift` | `false` | Requires a shift started in this resource. |
| `MaxActive` | `24` | Maximum active alerts. |
| `AlertDuration` | `300` | Seconds before an unanswered alert expires. `0` never expires. |
| `Sound` | `true` | Plays a sound on new alerts. |
| `Toast` | `true` | Shows a corner popup on new alerts. |
| `MaxToasts` | `1` | Popups shown at once. |
| `ToastCooldown` | `8` | Seconds between popups. |
| `ToastDuration` | `6` | Seconds a popup stays visible. |
| `AutoWaypointOnRespond` | `true` | Sets a waypoint when a medic responds. |
| `AutoAlertOnDown` | `true` | Lists every downed player automatically. |
| `ToastOnAutoAlert` | `false` | Shows a popup for automatic alerts. |
| `CreateBlipOnAlert` | `false` | Adds a map blip as soon as an alert arrives. |
| `CreateBlipOnRespond` | `true` | Adds a map blip when a medic responds. |
| `Blip` | table | Blip `sprite`, `color`, `scale`, `flash`, `duration` and `shortRange`. |

### External

| Option | Default | Description |
| --- | --- | --- |
| `Bridge` | `false` | Sends distress calls to your dispatch script through MTL-Bridge. |
| `Tablet` | `false` | Sends calls to MTL-Advanced-Tablet. |
| `Notify` | `false` | Sends a framework notification for new alerts. |

## Config.AmbientNpc

Injured civilians in the world can create EMS alerts.

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Turns ambient NPC patients on or off. |
| `DisableAiAmbulance` | `true` | Blocks GTA's AI ambulances. |
| `DisableAiFire` | `false` | Blocks GTA's AI fire services. |
| `AlertOnInjured` | `true` | Creates an alert when a civilian goes down. |
| `RequireEmsOnline` | `true` | Only creates alerts when EMS players are online. |
| `RequireOnShift` | `false` | Only creates alerts when someone is on shift. |
| `VehicleHitsOnly` | `false` | Limits alerts to vehicle collisions. |
| `ReportDistance` | `120.0` | How close the reporting player must be. |
| `Cooldown` | `90` | Seconds before the same ped can alert again. |
| `TreatDistance` | `3.5` | Treatment distance. |
| `Payment` | `75` | Bank payout for a successful treatment. `0` pays nothing. |
| `KeepMissionEntity` | `true` | Keeps the ped from despawning once treatment starts. |

## Config.NpcCalls

Optional scripted calls at saved call spots. These need the built-in dispatch board.

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `false` | Turns scripted calls on or off. |
| `DisableAiAmbulance` | `true` | Also blocks GTA's AI ambulances. |
| `DisableAiFire` | `false` | Blocks GTA's AI fire services. |
| `RequireOnShift` | `true` | Only creates calls when someone is on shift. |
| `MinTimeBetweenCalls` | `3` | Minimum minutes between calls. |
| `MaxTimeBetweenCalls` | `8` | Maximum minutes between calls. |
| `Toast` | `true` | Shows a popup for scripted calls. |
| `LegacyClientLoop` | `false` | Uses the older client-side call loop when `Enabled` is `false`. |

## NPC patients and pay

| Option | Default | Description |
| --- | --- | --- |
| `Config.BaseXPPerTreatment` | `50` | Base XP for treating a patient. |
| `Config.NPCMaxHealth` | `200` | Maximum NPC patient health. |
| `Config.TransportPayment` | `300` | Payout for transporting a patient. |
| `Config.BirthDates` | table | Years, months and days used for patient birth dates. |
| `Config.VitalsPosition` | `'topleft'` | Vitals panel position: `'topleft'`, `'topright'`, `'center'`, `'bottomleft'` or `'bottomright'`. |

`Config.NPCHealPercent` is also defined here, but `shared/locations.lua` replaces it. Edit that file instead.

### Config.PatientHud

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Shows the patient HUD. |
| `Position` | `'middleright'` | `'middleright'`, `'middleleft'`, `'topright'`, `'topleft'`, `'bottomright'` or `'bottomleft'`. |
| `Interval` | `1000` | Refresh interval in ms. |

## Jobs and stations

| Option | Default | Description |
| --- | --- | --- |
| `Config.AmbulanceJobs` | `ambulance`, `doctor` | Jobs that can work as EMS. |
| `Config.AmbulancePeds` | `{}` | Filled from the database at runtime. Leave empty. |
| `Config.AmbulancePedsSeed` | 2 stations | Stations imported by the seed conversion in `/emsadmin`. |
| `Config.PedScenarios` | 8 scenarios | Scenarios available for desk peds. |
| `Config.Interaction` | `'Open EMS Menu'`, `2.5` | Label, icon and distance for the desk menu. |

## Config.StaffBlips

Coworkers with the same job see each other on the map. Each job has an `onFoot` and an `inUnit` style with `sprite`, `color`, `scale` and `shortRange`.

| Option | Default | Description |
| --- | --- | --- |
| `ambulance` | Red blips | Style for the `ambulance` job. |
| `doctor` | Green blips | Style for the `doctor` job. |
| `extraUnitModels` | Not set | Optional list of vehicle models treated as EMS units. |

`Config.Ambulances` also supplies EMS unit models. Because its `vehicles` key is repeated, only the last list is used. Put your vehicles in one list or in `extraUnitModels`.

## Config.Crew

| Option | Default | Description |
| --- | --- | --- |
| `maxSize` | `6` | Maximum crew members. |
| `inviteTimeout` | `90` | Seconds before an invite expires. |
| `supervisorMinGrade` | `3` | Minimum job grade to supervise lower-ranked crew. |

Crews are managed from the Crew tab in MTL-Advanced-Tablet.

## Config.Injuries

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Turns the injury system on or off. |
| `MinDamage` | `5` | Ignores hits smaller than this. |
| `NotifyOnHit` | `true` | Notifies the player when a body part is hurt. |
| `ReminderInterval` | `90` | Seconds between pain reminders. `0` turns them off. |
| `LimpClipset` | `'move_m@injured'` | Walking style while limping. |
| `DisableSprintWhenLimp` | `true` | Blocks sprinting while limping. |
| `Stumble.Enabled` | `true` | Players can stumble with leg or spine injuries. |
| `Stumble.WalkChance` | `8` | Percent chance while walking. |
| `Stumble.RunChance` | `22` | Percent chance while running. |
| `Stumble.CooldownMs` | `8000` | Time in ms between stumbles. |
| `WoundStates` | Minor to Critical | Names for severity levels 1 to 4. |

## Config.CheckIn

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Lets civilians check in at desk peds. |
| `Label` | `'Hospital Check-In'` | Target label. |
| `Icon` | `'fas fa-notes-medical'` | Target icon. |
| `ProgressMs` | `6000` | Treatment time in ms. |
| `Account` | `'bank'` | `'bank'` or `'cash'`. |
| `Cost.perPart` | `250` | Price for each injured body part. |
| `Cost.healthyVisit` | `100` | Price when nothing is injured. |
| `Cost.revive` | `2000` | Price for a dead or laststand admission. |
| `Cost.max` | `5000` | Maximum price per visit. |

## Config.PatientExam

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Lets EMS examine other players. |
| `Label` | `'Examine Patient'` | Target label. |
| `Icon` | `'fas fa-stethoscope'` | Target icon. |
| `Distance` | `2.8` | Interaction distance. |
| `ProgressMs` | `5000` | Exam time in ms. |

## Config.Treatments

Each entry is keyed by item name. Keep the 20 default item names, since the resource registers those items as usable.

### _defaults

| Option | Default | Description |
| --- | --- | --- |
| `ProgressMs` | `5000` | Treatment time in ms. |
| `Distance` | `2.5` | Distance to treat another player. |
| `AllowSelf` | `true` | Allows using the item on yourself. |
| `MaxParts` | `1` | Body parts treated per use. |
| `ClearParts` | `true` | `true` clears the injury. `false` lowers its severity by one. |
| `HealAmount` | `10` | Health restored. |
| `Anim` | table | Animation `dict`, `clip` and `flag`. |

### Item options

| Option | Description |
| --- | --- |
| `Label` | Display name. |
| `Mode` | Treatment behavior. See below. |
| `MinSeverity`, `MaxSeverity` | Severity range the item treats, from 1 to 4. |
| `AllowedParts` | Body parts the item can treat. Omit for all parts. |
| `InjuryTypes` | `trauma`, `gunshot`, `stab`, `impact`, `beat` or `burn`. Omit for all types. |
| `RequireBleeding` | Only works on bleeding wounds. |
| `RequireInjuredOrDown` | Patient must be injured or down. |
| `RequireDownOrCritical` | Patient must be down or have a critical injury. |
| `StrongRevive` | Clears all injuries after a revive. |
| `PainReliefMs` | How long pain relief lasts in ms. |
| `FailMessage` | Message shown when the item cannot be used. |

### Modes

| Mode | Effect |
| --- | --- |
| `wound` | Default. Treats matching body parts. |
| `stabilize` | Restores health and keeps injuries. |
| `oxygen` | Restores health and resets needs. |
| `bvm`, `naloxone` | Restores health and revives a downed patient. |
| `revive` | Revives a downed patient. |
| `epi` | Treats a critical wound and revives a downed patient. |
| `painkillers` | Temporarily suppresses pain. |

### Default items

| Item | Treats | Health |
| --- | --- | --- |
| `gauze` | Minor wounds | 8 |
| `pressure_bandage` | Head, neck and torso bleeding | 12 |
| `tourniquet` | Limb bleeding | 15 |
| `trauma_dressing` | Severe and critical wounds | 18 |
| `burn_dressing` | Burns | 14 |
| `chest_seal` | Gunshot and stab wounds to the chest | 20 |
| `splint` | Broken limbs | 10 |
| `sling` | Arm and hand injuries | 8 |
| `pelvic_binder` | Lower body injuries | 16 |
| `cervical_collar` | Neck injuries | 10 |
| `spinal_board` | Spine injuries, other players only | 12 |
| `medical_bag` | Up to two light injuries | 20 |
| `iv_bag` | Stabilizes injured or downed patients | 45 |
| `oxygen_mask` | Breathing support | 25 |
| `bag_valve` | Downed or critical patients | 35 |
| `aed` | Revives a downed patient | 0 |
| `defibrillator` | Revives and clears all injuries | 0 |
| `epinephrine` | Critical wounds or downed patients | 40 |
| `naloxone` | Downed or critical patients | 30 |
| `pain_killers` | Pain relief for 3 minutes | 5 |
