# Entreno Tab: Content Model

Status: settled for implementation. This defines what the **Entreno** tab contains and how
training is logged. It follows the same method as `docs/hoy-dashboard.md`: take proven
patterns from established apps, then cut everything FitOS cannot support in the MVP.

## Purpose and constraint

Entreno is where the member acts on training. Unlike Hoy, this tab is interactive:

- Start, resume, and finish a session.
- Log strength sets or a cardio activity.
- Create, edit, archive, and reuse routines.
- Browse session history and session detail.
- Manage the exercise library and aliases.

Hard constraints:

- Strength and cardio only. No sport-specific tracking beyond duration, distance, and
  optional heart rate.
- Manual logging plus file imports. No wearable, HealthKit, Health Connect, or
  provider sync.
- Routines are flat plans. No weekly calendar, periodization, mesocycles, or
  auto-generated programming.
- Imported sessions are editable, but keep their source badge and provenance. Reverting
  a batch keeps locally edited sessions, marks them `reverted_with_local_changes`, and
  reports them instead of silently deleting the member's work.
- There is no rest timer in the MVP. The member uses their own timer.
- Exercise progression and weekly analytics live in Progreso, not here.

## Jobs

1. "I am at the gym and need to log this set in under five seconds."
2. "I want to repeat the routine I did last week without re-entering it."
3. "I want to see what I lifted last time for this exercise."
4. "I finished; I want to confirm the session and move on."
5. "I want to find an old session or exercise and check what happened."
6. "My trainer assigned me a routine; I want to review it and start it."
7. "I imported history; I want to see it without confusing it with my manual logs."

## Cross-app patterns

| App | Relevant pattern | Take | Avoid |
| --- | --- | --- | --- |
| Hevy | Routine list with a start action, active workout with set rows, previous performance per exercise, rest timer, workout history, personal records. | Routine reuse, previous-set reference, quick set completion, compact history. | Social feed, muscle-split dashboards, excessive customization. |
| Strong | Minimal active-workout screen, set rows, rest timer, history, personal records. | The five-second set interaction and a calm logging screen. | Deep settings and superset complexity in the core flow. |
| Fitbod | Generated workouts based on recovery and equipment. | Clear exercise substitution when equipment is unavailable. | Algorithmic workout prescription and recovery scoring. |
| Boostcamp / Juggernaut | Multi-week programs with prescribed progression. | Clear routine detail with target sets and reps. | Program engine, week/day calendar, auto-progression. |
| TrainingPeaks | Structured workouts, compliance, load metrics. | Structured target display and a clear planned-vs-performed distinction. | TSS, CTL/ATL, calendar planning, device sync. |
| Trainerize / TrueCoach | Coach assigns workouts; client logs and comments. | Assigned-routine snapshot with provenance and member ownership. | Chat, compliance scoring, coach dashboards inside the member app. |
| Strava | Activity feed, segments, personal records. | Clean activity summary and source attribution. | Feed, segments, kudos, leaderboards. |
| Garmin Connect / Apple Fitness | Activity rings, device-recorded workouts, rich metrics. | Clear session summary and history grouping. | Rings, readiness, wearable dependency, calorie estimates. |
| Peloton / Nike Training Club | Guided classes and video. | Strong exercise imagery and clear targets. | Video classes, instructor content, subscriptions. |

The filter: if a pattern needs a weekly schedule, wearable data, recovery scoring, or
an algorithm that decides what the member should lift, it is not in the MVP.

## Tab structure

Proposed default: a start surface, a weekly snapshot, and two segments.

```text
┌ Entreno ─────────────────────────────────────────────────────────────┐
│ Hero: Continuar sesión / Empezar rutina / Entreno libre              │
│ Week summary: 2 sesiones · 12.450 kg · 3 h 10 min                    │
├ Rutinas ──────────────────────────────┬ Sesiones ────────────────────┤
│ Most recent routine card              │ Recent sessions list         │
│ Other routines                        │ Load more                    │
│ Archived routines link                │                              │
└──────────────────────────────────────────────────────────────────────┘
```

- **Rutinas** (default): most recently performed routine first, then the rest, then an
  archived link.
- **Sesiones**: reverse-chronological history, grouped by week or month.
- The hero and week summary stay above the segments on mobile.
- The exercise library is a secondary destination, reachable from the routine editor, the
  session logger, and a link in the Rutinas segment. It is not a third segment and does
  not take a top-bar slot.

Why segments instead of a single long scroll: routines and history have different
intents, and history grows without bound. A segment keeps the first screen stable.

### Entreno home modules

| # | Module | Question it answers | Content | Navigation |
| --- | --- | --- | --- | --- |
| 1 | Start hero | What do I do right now? | Continue draft, start the most recent routine, or start an empty session | Session logger |
| 2 | Week summary | How is this week going? | Sessions completed, volume or duration, active days, **Editar objetivo** | Progreso; target sheet |
| 3 | Assigned routine | Did my trainer give me something? | Trainer name, routine name, assigned date, exercise count | Routine detail |
| 4 | Most recent routine | What am I following? | Routine name, exercise count, last performed, start | Routine detail |
| 5 | Routine list | What else can I reuse? | Name, exercise count, last performed, overflow menu | Routine detail |
| 6 | Recent sessions | What did I do lately? | Date, name/type, duration, volume or distance, source badge | Session detail |
| 7 | Empty state | What if there is nothing? | Two routes: create a routine or import history | Routine editor, Importar |

Assigned routine appears only when an active trainer relationship has assigned one.
When the relationship ends, the card disappears; the routine remains in the routine
list with provenance and a neutral "Relación finalizada" note.
The hero is always present. Week summary appears once there is at least one session;
otherwise it shows a one-line empty message.

The week summary includes an **Editar objetivo** action that opens a small sheet with a
number input for the weekly session target. The target defaults to 3 and is shown
read-only in Progreso and Hoy. A change made during the week applies from the next
Monday; the current week keeps the target it started with, and the sheet says so.

## Screens

### 1. Routine list

- Most recent routine: larger card with name, exercise count, last performed, and a
  primary "Empezar" action.
- Other routines: compact rows or cards with name, exercises, last performed, and an
  overflow menu: edit, duplicate, archive, delete.
- Archived routines: separate screen or expandable section; read-only until restored.
- Create routine: primary action in the section header.
- Sort: unarchived first, then most recently performed, then name. No manual drag order
  in the MVP.

### 2. Routine detail

- Header: name, exercise count, approximate duration range when targets exist, last
  performed, source (member-created or trainer-assigned).
- Ordered exercise list with target sets, reps, and optional notes.
- Actions: start, edit, duplicate, archive, delete.
- Trainer-assigned routines show trainer name, assignment date, and a provenance note.
  The member can edit their copy; the trainer's template is not changed.
- Delete confirmation explains that past sessions are not deleted.

### 3. Routine editor

Routes: `/app/entreno/rutinas/nueva` for a new routine and
`/app/entreno/rutinas/[id]/editar` for an existing one.

- Name, optional description, ordered exercise list.
- Add exercise through a searchable full-screen picker.
- Per exercise: target sets, target reps (or time/distance for cardio), optional notes,
  reorder, remove.
- Duplicate exercise is allowed but flagged; the member can keep it.
- Save is explicit. Leaving with unsaved changes asks before discarding.
- Advanced structure (supersets, drop sets, warm-up set types, percentage of 1RM) is
  out of the MVP.

### 4. Session logger

Routes: `/app/entreno/sesiones/nueva` for a new session. A draft resumes at
`/app/entreno/sesiones/[id]`, which also serves as the completed-session detail.

Entry modes:

- From a routine: prefilled exercises and targets.
- Empty session: add exercises as you go.
- Resume: an unfinished draft reopens exactly where it was.
- Start while a draft exists: "Empezar" on a routine opens a sheet that names the draft
  (routine, completed sets, last saved). Actions: **Continuar** (primary), **Descartar y
  empezar** (destructive, confirmed, states that the draft's sets are lost) and
  **Cancelar**. While a draft exists, the start action on routine cards is secondary.

Strength layout:

```text
┌ Back ── Torso A ─────────────────────────── 00:42:10 ── Terminar ┐
│ Press banca                                                        │
│ Última vez: 80 kg × 8 · 80 kg × 7                                  │
│ #   kg      reps    ✓                                              │
│ 1   80      8       ✓                                              │
│ 2   80      7       ✓                                              │
│ + Añadir serie                                                     │
│ Notas del ejercicio                                                │
├ Sentadilla ────────────────────────────────────────────────────────┤
│ ...                                                                │
└────────────────────────────────────────────────────────────────────┘
```

- Each set row: set number, weight, reps, completion check. Numeric keypad and large
  touch targets.
- "Última vez" shows the most recent non-deleted session with the same exercise.
- Add set copies the previous set's values.
- Reorder or remove exercises; add an exercise mid-session.
- Exercise notes are optional and local to the session.
- Finish opens a summary: duration, sets, volume, and any new personal records. Save or
  keep editing.
- Discard requires confirmation and explains that the draft will be lost.
- Autosave on every set change; one active draft per member.
- Stale save: when a device saves an outdated draft version, the server keeps the saved
  version and the logger shows an alert that names the conflict. The member's unsaved
  input stays on screen and **Terminar sesión** is disabled until the member loads the
  latest version. Loading it replaces the logger with the saved version and keeps the
  unsaved input as a read-only list, "Tus cambios sin guardar" (exercise and kg × reps),
  that the member can re-enter by hand. There is no automatic merge. The list lasts for
  the current session on that device and is dropped once the member dismisses it.

Cardio layout:

- Activity type (run, walk, cycle, row, other).
- Duration (required), distance (optional), average heart rate (optional), notes.
- No calorie estimate.
- Finish saves and shows the summary.

Mixed sessions are out of the MVP: a session is strength or cardio, not both. A member
who lifts and runs logs two sessions.

### 5. Session detail

- Header: name/type, date and time, duration, source.
- Strength: exercises with performed sets, volume per exercise, notes.
- Cardio: duration, distance, optional heart rate, notes.
- Source badge and provenance link for imported sessions.
- Actions: repeat session, edit, delete. Imported sessions are editable too and keep
  their source badge and import batch link.
- Reverting the import batch keeps any session edited after import, marks it
  `reverted_with_local_changes`, and lists it in the batch report. Unedited imported
  sessions are removed by the revert.

### 6. Exercise library

- Search by name; filter by type (strength, cardio) and muscle group if populated.
- Exercise detail: name, type, muscle group/equipment if known, personal history
  summary, and latest performance.
- Create custom exercise: name, type, optional muscle group/equipment.
- Aliases are managed through import review and exercise detail; the member can map an
  imported name to a canonical exercise.
- The library is shared; a member cannot edit another member's custom exercise.
- The MVP seeds a curated library of common strength and cardio exercises by migration.
  Exercises are never AI-generated, and members can always create a custom exercise.

### 7. Empty states

- No routines: "Crea tu primera rutina" with a create action and a secondary import
  link.
- No sessions: explain that finished sessions appear here, with a start action when a
  routine exists.
- No exercises beyond the seed library: explain that imported names can be mapped.

## Data rules

- **Volume:** sum of `weight × reps` for completed strength sets. Bodyweight sets with
  zero weight contribute reps but not volume. Show volume in the member's chosen
  display unit.
- **Duration:** elapsed time from start to finish. No pause semantics in the MVP.
- **Weekly session target:** member-set number of sessions per week, default 3,
  editable from the Entreno week summary. It is the shared input for the training
  streak, weekly consistency on Hoy, and Progreso. It is never inferred from a routine.
  The target is locked at the start of each week; a change applies from the next Monday
  and does not re-evaluate past weeks.
- **Session order:** the member can reorder exercises and sets freely during a session.
  The performed session records the actual order; the routine and its targets are not
  modified.
- **Sets:** ordered by position; each set stores weight, reps, and completion. Only
  completed sets count toward volume and personal records.
- **Previous performance:** latest non-deleted session with the same canonical
  exercise, excluding the current session.
- **Personal record:** the heaviest completed set for an exercise, with reps shown as
  context. No estimated-1RM formula in the MVP. PR detection is computed, not stored.
- **Routine estimate:** based on target sets and an assumed per-set duration; show a
  rough range only on routine detail, label it as an estimate, and keep it simple.
- **Units:** metric storage. Members can display weight and volume in kg or lb;
  distance stays km. Use the Spanish decimal comma in the UI. Display conversion is
  presentation-only; original values and units stay in provenance.
- **Time zone:** sessions use the member's timezone for the displayed date and week
  grouping; timestamps stay UTC.
- **Source:** every session and set carries `manual` or an import batch reference.
  Imported values are never presented as manual.
- **Edited imports:** an imported session keeps its source badge after editing. Revert
  preserves edited records and reports them; it never silently overwrites member edits.
- **Deletion:** deleting a session recalculates volume, PRs, and streaks. Deleting a
  routine never deletes sessions performed from it.
- **Trainer assignment:** the member receives a snapshot. Later trainer edits do not
  change the member's copy.
- **Imported history:** included in weekly summaries and clearly source-badged. No
  per-source filter in the MVP.

## Mobile behavior

- Hero and week summary above the fold; segments directly below.
- Routine cards are compact; the start action is visible without opening the card.
- The session logger is the hardest screen:
  - One set row per line, no horizontal scroll.
  - Numeric keypad for weight and reps. No steppers in the MVP: add set copies the
    previous set, so repeating a load is a single tap on the completion check.
  - Sticky finish action pinned to the bottom edge with safe-area padding. The logger is
    a focused flow and hides the bottom bar while the session is a draft; the detail of a
    finished session at the same route keeps it. Back returns to Entreno, where the
    draft appears as the hero.
  - No rest timer in the MVP; do not reserve space for one.
  - Add-exercise opens a full-screen search, not a nested modal.
- Session detail uses stacked definition rows, not tables.
- The routine editor uses a step flow on mobile: exercises, targets, review. Advanced
  editing can be desktop-first if needed.
- Exercise picker and food-style search are full-screen routes.

## States and errors

- Loading skeletons match the final layout.
- Empty states offer one primary action and one secondary escape.
- Save errors keep the entered values and offer retry.
- There is no offline mode. If a save fails, the current input stays on screen and in
  local draft storage until retry, and the UI says the session is not yet saved.
- A deleted or reverted imported session disappears from history and summaries; the
  detail page shows a clear "no disponible" state.

## Out of scope

- Weekly calendar, scheduled training days, "hoy toca".
- Auto-generated workouts, auto-progression, deload logic, mesocycles.
- Supersets, drop sets, warm-up set types, AMRAP notation, percentage of 1RM.
- RPE/RIR and readiness-based load adjustments.
- Rest timer and rest notifications.
- Plate calculator, 1RM estimation, velocity tracking.
- Video, classes, instructor content, subscriptions.
- Muscle heatmaps and body diagrams.
- Wearable sync, HealthKit, Health Connect, Strava, Garmin.
- Social feed, challenges, leaderboards, kudos.
- Calorie estimates from training.
- Chat with a trainer inside the session logger.

## Decisions

Confirmed:

1. **Landing model:** hero + Rutinas/Sesiones segments.
2. **Session type:** strength or cardio per session; no mixed sessions.
3. **Imported sessions:** fully editable after import, with source badge and revert
   semantics that preserve local edits.
4. **Rest timer:** not in the MVP.
5. **Hero:** promote the most recently performed routine.
6. **Weekly session target:** member-set, default 3, editable from the week summary;
   shared by Hoy and Progreso.
7. **Draft behavior:** one active draft per member, autosaved on every set change, with
   cross-device resume.
8. **Units:** metric storage; kg/lb display preference; km for distance; original units
   preserved in provenance.
9. **Personal record:** heaviest completed set, with reps shown as context; no estimated
   1RM.
10. **Trainer-assigned routine editing:** the member can edit their copy; the trainer's
    template is unchanged.
11. **Routine estimate:** duration appears only on routine detail; show a rough range
    when targets exist, omit otherwise. Cards do not show duration.
12. **Exercise library:** curated seed library plus member-created custom exercises.
13. **Session order:** free reordering of exercises and sets mid-session; the routine
    and its targets stay unchanged.

Resolved details:

1. **Exercise library scope:** resolved. A curated seed library plus member-created custom
   exercises. Exercises are seeded by migration, never generated by AI.
2. **Exercise order in a session:** resolved. The member can reorder exercises and sets
   freely mid-session; the routine and its target sets stay unchanged.

## Delivery staging: propose 01

Propose 01 delivers part of this tab. The rest arrives with the proposes that provide its data.

- **Weekly session target:** deferred to propose 08b together with the streak. Propose 01 shows sessions, volume and the week range in the week summary, with no target, no "Editar objetivo" action and no "n de m" framing. When 08b introduces the target, weeks before it are evaluated with the default of 3, since no member could change it earlier.
- **Hero:** three states and no "Entreno libre" (propose 03). With a draft, the hero is "Sesión en curso" with **Continuar sesión**. With no draft and at least one routine, it shows the most recent routine with **Empezar** as the primary action. With no draft and no routines, it is the empty state "Crea tu primera rutina" with one action, **Crear rutina**; the import link arrives with propose 11.
- **Routine actions:** edit only. Routine cards have no overflow menu; the card opens the routine detail, where **Editar** and **Empezar** are available. Duplicate, archive and delete arrive with propose 05.
- **Seed catalog:** about 60 strength exercises seeded by migration, covering barbell, dumbbell, machine, cable and bodyweight work for upper body, lower body and core. Canonical names are in Spanish and each exercise has a stable English `slug` used as the key for import aliases (propose 11). Muscle group and equipment are stored but not shown; the picker searches by name only. The list is proposed by the team and reviewed by the product owner before it enters the migration.
- **Units:** the kg/lb display preference is part of propose 01 (Ajustes > Perfil), with kg by default. Storage stays metric and display conversion is presentation-only.
- **Timezone change:** dates and weeks are derived at read time from the stored UTC timestamp and the member's current timezone. Changing the timezone in Ajustes recalculates the grouping of every session and weekly figure, and a session near a Monday boundary can move to another week. Ajustes states this before saving. Timestamps are never rewritten.
