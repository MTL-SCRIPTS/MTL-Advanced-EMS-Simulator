# certifications.lua

`shared/certifications.lua` defines the certifications medics can earn by passing an exam.

## Config.CertificationExam

| Option | Default | Description |
| --- | --- | --- |
| `passScore` | `80` | Percent needed to pass. |
| `questionsPerExam` | `5` | Maximum questions per attempt. |

## Config.Certifications

| Certification | Category | Level | Requirement |
| --- | --- | --- | --- |
| Basic Life Support (BLS) | Core | 1 | None |
| Emergency Medical Technician (EMT) | Core | 3 | 10 calls responded |
| Advanced Cardiac Life Support (ACLS) | Advanced | 6 | 15 lives saved |
| Pediatric Advanced Life Support (PALS) | Specialty | 8 | 25 patients healed |
| Pre-Hospital Trauma Life Support (PHTLS) | Specialty | 10 | 40 calls completed |
| Hazmat Medical Operations (HAZMAT) | Specialty | 12 | None |
| Flight Paramedic (CFP) | Elite | 15 | 75 lives saved |
| Tactical Emergency Casualty Care (TECC) | Elite | 18 | 100 calls completed |

### Certification fields

| Field | Description |
| --- | --- |
| `id` | Unique ID saved to the database. |
| `name`, `short` | Full and short names. |
| `description` | Summary shown in the menu. |
| `icon` | Font Awesome icon. |
| `category` | Group name. |
| `requiredLevel` | Minimum level to take the exam. |
| `statGate` | Optional statistic requirement, or `nil`. |
| `questions` | Exam questions. |

`statGate` takes a `field` and a `value`. Available fields are `livesSaved`, `patientsHealed`, `callsResponded` and `callsCompleted`.

### Questions

```lua
{
    prompt = 'What is the correct adult compression rate for high-quality CPR?',
    options = {
        '60–80 per minute',
        '100–120 per minute',
        '140–160 per minute',
        'As fast as possible',
    },
    answer = 2, -- position of the correct option
},
```
