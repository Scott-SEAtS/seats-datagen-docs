# SEAtS Data Generator — POC v0.1

A local test data generation tool for SEAtS — the student engagement and attendance platform. Generates spec-compliant CSV files for all 15 SEAtS import types, ready for manual upload via the SEAtS admin panel.

**Built by:** Scott Kerr <skerr@seatssoftware.com>
**Status:** Hosted internal tool — multi-user, Firebase backend
**Stack:** React · TypeScript · Vite · JSZip · Firebase (Auth + Firestore + Hosting)
**URL:** https://seats-datagen.web.app

---

## Quick start

**Access the hosted tool:**
Go to https://seats-datagen.web.app and sign in with your `@seatssoftware.com` account. Contact Scott to get an account created.

**Run locally (development):**
```bash
npm install
npm run dev
```
Open http://localhost:5173 in your browser.

**Deploy updates:**
```bash
npm run build
firebase deploy --only hosting
```

---

## What it does

### Generation
- Generates realistic, spec-compliant test data for SEAtS import
- Supports all 15 import types in a single run
- Uses plain English prompts — describe what you want, the tool figures out the rest
- Exports correctly formatted CSVs ready for manual upload to the SEAtS admin panel

### Import types supported
| Type | Prompt keyword |
|---|---|
| Students | `students` |
| Timetables | `with timetables` |
| Student Badges | `with badges` |
| Swipes | `with swipes` (auto-includes badges) |
| Assessments | `with assessments` |
| Assessment Events | `with assessment events` |
| Tags | `with tags` |
| VLE Events | `with vle events` |
| Custom Fields | `with custom fields` |
| Rooms | `rooms` |
| Devices | `devices` |
| Schools, Courses & Modules (SCM) | `school` or `scm` |
| Staff | `staff` |
| Staff Security | `staff security` |
| Scheduled Activities | `scheduled` or `placement` |

> **What is SCM?** The Schools, Courses & Modules file creates the academic hierarchy in SEAtS — one row per module with its parent course and school denormalised onto each row. This establishes entities like `GD-SCH-001`, `GD-CRS-0001` and `GD-MOD-0001` in the environment so that student and timetable imports can reference them correctly. It should always be imported first when setting up a new environment.

### Example prompts

**Generating new students:**
```
5 students in GD-MOD-0001 and GD-MOD-0002
3 postgrad part-time students in GD-CRS-0002 with timetables
10 students with timetables, badges, swipes and assessments
5 Tier 4 international students, active status, full fields
8 students mix active suspended withdrawn with tags and custom fields
5 students with a mix of data
```

**Timetables with date ranges, days and times:**
```
1 student with timetable monday and wednesday september 2026 to june 2027
3 students in 5 modules with timetables monday tuesday wednesday thursday friday
1 student with timetable every monday 11am to 1pm from september 2026 to august 2027
```

**Timetables with attendance:**
```
3 students with timetable monday september 2026 to june 2027 mix of attendance
1 student with timetable monday 80% attendance september 2026 to june 2027
5 students with timetable poor attendance
5 students with timetable good attendance
3 students with timetable monday attended
```

**Appending timetables to existing students:**
```
add timetable for GD00000001 from september 2026 to june 2027 every monday and wednesday
add timetable for GD00000001 and GD00000002 every tuesday thursday 2pm to 4pm
update GD00000306-GD00000308 with timetabled events monday friday september 2026 to august 2027
update GD00000001 to GD00000010 with timetabled monday september 2026 to june 2027
```

**Updating attendance on existing students:**
```
update attendance for GD00000001 to GD00000005 24/06/2026 to 24/07/2026 attended
update attendance for GD00000001 september 2026 to june 2027 mix of attendance
update attendance for GD00000001 to GD00000010 september 2026 80% attendance
update attendance for GD00000001 24/06/2026 to 24/07/2026 absent
```

**Reference data exports (no students generated):**
```
export rooms, devices and schools courses modules
export staff and staff security
rooms export
```

**Combined imports:**
```
1 student with badges, tags, scheduled activities, swipes, assessments
```

---

## GD prefix convention (Generated Data)

All generated IDs use the `GD` prefix — instantly identifiable as test data in any environment, guaranteed not to collide with real institution records.

| Entity | Format | Example |
|---|---|---|
| Student | `GD00000000` | `GD00000001` |
| Staff | `GDSTF00000` | `GDSTF00001` |
| Badge | `GDBDG00000` | `GDBDG00001` |
| Module | `GD-MOD-0000` | `GD-MOD-0001` |
| Course | `GD-CRS-0000` | `GD-CRS-0001` |
| School | `GD-SCH-000` | `GD-SCH-001` |
| Room | `GD-ROOM-000` | `GD-ROOM-001` |
| Assessment | `GD-ASM-0000` | `GD-ASM-0001` |

---

## Seed reference data (GD University)

The built-in fake university used for all generated imports. Reference any of these in your prompts.

**Schools**
- `GD-SCH-001` — GD School of Computing
- `GD-SCH-002` — GD School of Business
- `GD-SCH-003` — GD School of Engineering

**Courses**
- `GD-CRS-0001` — GD BSc Computer Science
- `GD-CRS-0002` — GD MSc Data Science
- `GD-CRS-0003` — GD BComm Business
- `GD-CRS-0004` — GD MSc Finance
- `GD-CRS-0005` — GD BEng Mechanical Engineering

**Modules**
- `GD-MOD-0001` to `GD-MOD-0012` — see Seed data tab in the app for full list

**Site:** `GD-SITE-001` — GD Main Campus

---

## Environments

The app ships with three environments. Add more via the `+ Env` button.

| Environment | Type | Student cap |
|---|---|---|
| Clean Slate | Green — no confirmation needed | Unlimited |
| QA — Azure 01 | Amber — confirmation required | 50 per run |
| UAT — Client B | Amber — confirmation required | 50 per run |

Environments are colour-coded throughout the UI:
- 🟢 **Green** — Clean Slate, safe to generate freely
- 🟡 **Amber** — QA/UAT, confirmation modal before every run
- 🔴 **Red** — Production, generation blocked entirely

Each environment has its own isolated ID sequence counter and run history stored in Firestore. Environments are shared across all users — everyone sees the same history and sequences.

---

## Safety features

| Feature | What it does |
|---|---|
| Environment confirmation | Modal before generating into any UAT/production environment |
| Large run warning | Confirmation required for runs over 20 students |
| Environment cap | Generation blocked if student count exceeds environment limit |
| Pre-download validation | Checks mandatory fields, GD prefix, row count consistency before download |
| Mark as imported | Flag runs in history to prevent accidental re-upload |

---

## Timetable generation

Timetables are the most flexible generator. They support date ranges, specific days, custom times, attendance tracking, and appending events to existing students.

### Date ranges

```
september 2026 to august 2027
from sep 2026 to jun 2027
2026-09-01 to 2027-06-30
2026/2027 academic year
```

If no date range is given, defaults to the next 12 weeks from today.

### Days of the week

Each module gets a unique day, rotated across the pool so modules don't clash:
```
every monday
monday and wednesday
monday tuesday wednesday thursday friday
weekdays
```

If no days are specified, the generator automatically distributes modules across weekdays.

> **Multiple days = different modules get different days.** If you want the same module to have sessions on two days (e.g. lecture Monday + tutorial Wednesday), add `twice a week` or `2 sessions` to the prompt.

### Times

```
11am to 1pm
9am to 11am
14:00 to 16:00
```

Each module gets a different default time slot if no time is specified (09:00, 10:00, 11:00, 14:00, 15:00).

### Attendance

Attendance is set per student — each student gets a consistent attendance rate applied across all their session rows. Future-dated sessions are marked the same as past sessions, as SEAtS accepts both on import.

| Keyword | Behaviour |
|---|---|
| `"80% attendance"` | Every student attends 80% of sessions |
| `"attended"` | All sessions marked `MarkedAsAttended` |
| `"absent"` | All sessions marked `MarkedAsAbsent` |
| `"mix of attendance"` | Each student gets a random personal profile |
| `"poor attendance"` | Fixed 30% attendance rate |
| `"good attendance"` | Fixed 90% attendance rate |
| _(no keyword)_ | All `ATTENDANCE_STATUS` fields blank — scheduling only |

**Mix of attendance** assigns each student a profile drawn from a realistic distribution:
- 70% of students: good attenders (60–98%)
- 15% of students: low attenders (35–60%)
- 15% of students: poor attenders (0–35%)

The same rate is applied consistently across all that student's session rows — a 30% attender doesn't randomly attend 90% one week.

### How EVENT_IDs work

Each module gets a deterministic `EVENT_ID` based on its module ID — `GD-MOD-0001` always produces `GD-EVT-M0001-S01`. This means:
- All students in the same module share the same `EVENT_ID`
- New students added later use the same `EVENT_ID` as existing ones
- SEAtS recognises them all as attending the same scheduled event

### Appending timetables to existing students

Use an existing student ID or range — no student file is generated, only timetable rows:

```
add timetable for GD00000001 from september 2026 to june 2027 every monday
add timetable for GD00000001 and GD00000002 tuesday and thursday 2pm to 4pm
update GD00000306-GD00000308 with timetable monday september 2026 to august 2027
update GD00000001 to GD00000010 with timetabled monday and friday
update GD00000306 to 310 with timetable
```

Supported ID range formats:
- `GD00000306-GD00000308` — hyphen separated
- `GD00000306 to GD00000310` — word separated
- `GD00000306 to 310` — short form end number
- Up to 200 IDs per range

When no modules are specified in the prompt, the generator looks up the modules from the most recent run containing those student IDs.

### Updating attendance on existing students

Generates a timetable CSV with `ATTENDANCE_STATUS` set for the specified students and date range. The `EVENT_ID` + `STUDENT_ID` + `DAY` combination matches existing rows so SEAtS updates rather than duplicates (verify on first import):

```
update attendance for GD00000001 to GD00000005 september 2026 to june 2027 attended
update attendance for GD00000001 24/06/2026 to 24/07/2026 absent
update attendance for GD00000001 to GD00000010 september 2026 80% attendance
update attendance for GD00000001 september 2026 to june 2027 mix of attendance
```

> **Note on future-dated attendance** — SEAtS accepts future-dated `ATTENDANCE_STATUS` values on import. Whether engagement scores calculate correctly for future sessions should be verified on first import.

---

## Field modes

**Minimal** — mandatory fields + standard optional columns. Smaller file, faster to import.

**Full fields** — all non-deprecated columns included. Use when testing fields that depend on optional columns being present. Add `full fields` to your prompt or toggle in the side panel.

---

## Data quality

- 110 unique forenames (55M / 55F), 59 surnames
- 6,490 full name combinations
- DOB range across 18 years (~6,570 possible dates)
- ~42 million unique name + DOB combinations before any repetition
- Realistic Irish names and addresses
- Nationality pool: Irish (domestic), 16 EU countries, 16 international countries — assigned per student based on visa status

**Per-student variation (mix mode):**
Add `mix` to any prompt to randomise the following fields independently per student:

| Field | Mix behaviour |
|---|---|
| Nationality | 75% Ireland, 25% EU — or international for Tier 4 |
| Visa / Tier 4 | ~30% get visa=Y |
| MOA | ~45% part-time, rest full-time |
| Admin area | ~40% postgrad, rest undergraduate |
| Status | 57% active, 29% suspended, 14% withdrawn |
| Attendance | Each student gets a unique personal rate (see Timetable section) |

Example: `"5 students with a mix of data"` produces 5 students each with different nationalities, statuses, enrolment types and attendance profiles.

---

## Persistence

Sequences, run history, and environments are stored in Firestore and shared across all users. UI preferences (dark mode, field mode) remain in browser localStorage.

**Firestore collections:**
```
environments/    — shared environment list and config
sequences/       — atomic ID counters per environment (collision-safe)
runs/            — run history per environment with attribution
users/           — user profiles and last seen
presence/        — active user tracking (updated every 60s)
auditLog/        — all generation and import events (90-day TTL)
promptHistory/   — last 10 prompts per user
```

**Atomic ID sequences** — two users generating simultaneously will always receive different ID ranges. Guaranteed by Firestore transactions.

**User accounts** are created manually in Firebase console by an admin. Users cannot self-register. Password reset is available via the login screen.

---

## Recommended import order

When importing into a clean or new environment, order matters. SEAtS student and timetable records reference entities (rooms, staff, modules) that must exist before they can be linked correctly.

| Step | Import type | Notes |
|---|---|---|
| 1 | **Devices** | Card readers — foundation for swipe processing |
| 2 | **Rooms** | Physical spaces referenced by timetables and devices |
| 3 | **Staff** | Tutor records referenced by students and timetables |
| 4 | **Students** | Core student records — most other imports depend on these |
| 5 | **Student Badges** | Links badge numbers to existing student records |
| 6 | **Tags** | Links to existing student records |
| 7 | **Scheduled Events** | Links to existing student and room records |
| 8 | **Events (VLE)** | Links to existing student records |
| 9 | **Scheduled Activities** | Links to existing student records |
| 10 | **Swipes** | Requires badges, rooms and devices to already exist |
| 11 | **Staff Security** | Assigns staff visibility — staff must exist first |
| 12 | **Assessments** | Links to modules — students should exist first |
| 13 | **Assessment Events** | Links to students and assessments — both must exist first |
| 14 | **Custom Fields** | Links to existing student records |
| 15 | **Schools, Courses & Modules (SCM)** | Academic hierarchy — can be imported last as students carry school/course/module data inline |

> **Existing environments** — if you are importing into an environment that already has real data (rooms, staff, devices etc.), you can skip steps 1–3 and go straight to Students. The GD seed data will coexist alongside real institution data.

> **SCM goes last** — unlike what you might expect, Schools, Courses & Modules is imported last in the SEAtS recommended order. Student records carry school, course and module data inline so the hierarchy is established through the student import itself. The SCM import is used to enrich or correct that hierarchy rather than create it upfront.

> **Swipes are dependency-heavy** — they require badges, rooms and devices to all exist first. If swipe rows fail to process, check these three imports landed correctly before re-attempting.

---

## What's built vs planned

### Built
- All 15 SEAtS import types
- Plain English prompt interface with per-user recent prompt history
- Timetable date ranges, day/time specification, multi-module scheduling
- Per-student attendance profiles — fixed rate, mix mode, poor/good keywords
- Attendance update mode — update `ATTENDANCE_STATUS` on existing student timetable rows
- Append mode — add timetable events to existing students by ID or ID range (up to 200)
- Per-student field variation — mix mode for visa, MOA, admin area, status, nationality
- Dynamic academic year dates — cohort, module, timetable dates all derived from prompt
- Multi-environment support with isolated sequences and run history
- **Firebase backend** — Firestore for all data, atomic ID sequences, shared across users
- **Authentication** — email/password login restricted to `@seatssoftware.com`
- **Active user presence** — see who else is using the tool in real time
- **Run attribution** — every run shows who generated it
- **Audit log** — all actions logged with user and timestamp (90-day retention)
- Pre-download validation
- Safety modals — environment confirmation, large run warning, cap enforcement
- Dark mode
- testData.ts proof of concept generation
- Hosted on Firebase Hosting — https://seats-datagen.web.app

### Planned features

- **Direct import mode** — push CSVs to SEAtS admin API without manual upload, alongside the current file export mode
- **Per-user environment permissions** — restrict who can generate for which environments, role-based access
- **Claude AI integration** — natural language interpreted by `claude-sonnet-4-6` via Anthropic API for complex scenario understanding
- **Post-import verification** — query SEAtS to confirm data landed correctly after import
- **testData.ts full dynamic generation** — verify values against live environment post-import rather than deriving from generation config
- **Scenario library** — save named scenarios for one-click generation of common test setups
- **Student update mode** — generate update rows (`ACTIONFLAG = U`) to modify specific fields on existing students
- **Bulk student operations** — suspend, withdraw or re-enrol ranges of existing students
- **Data browser** — query what GD students currently exist in each environment via Firestore

---

## Reminders for next development phase

> **ID collisions** — already handled via Firestore transactions. `issueIdsFromFirestore` uses `runTransaction` so concurrent users always get different ID ranges.

> **Per-user permissions** — when multi-user support is added, environments should have an allowed-users list. Prevent junior team members or external users from generating into production-adjacent environments.

> **Import mode split** — the architecture already has a clean seam for this. The `downloadZip()` function is the export adapter. A `postToSEAtS()` adapter can replace or sit alongside it without touching the generation engine.

---

## Type check

```bash
npm run type-check
```
