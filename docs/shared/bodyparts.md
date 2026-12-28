# bodyparts.lua

`shared/bodyparts.lua` defines the body parts used by the injury system.

## Config.BodyParts

Each part has a `label` shown to players and `causeLimp`, which makes the player limp when that part is injured.

| Part | Label | Causes limp |
| --- | --- | --- |
| `HEAD` | Head | `false` |
| `NECK` | Neck | `false` |
| `SPINE` | Spine | `true` |
| `UPPER_BODY` | Upper body | `false` |
| `LOWER_BODY` | Lower body | `true` |
| `LARM`, `RARM` | Left arm, Right arm | `false` |
| `LHAND`, `RHAND` | Left hand, Right hand | `false` |
| `LFINGER`, `RFINGER` | Left fingers, Right fingers | `false` |
| `LLEG`, `RLEG` | Left leg, Right leg | `true` |
| `LFOOT`, `RFOOT` | Left foot, Right foot | `true` |

Keep the part IDs unchanged. `Config.Treatments` and `Config.Bones` refer to them.

## Config.Bones

Maps GTA ped bone IDs to a body part. For example, `[31086] = 'HEAD'` counts hits to the head bone as head damage.
