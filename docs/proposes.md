# FitOS proposes

Ordered list of proposes derived from the [proposal backlog](proposal-backlog.md). Each row becomes one folder in `propose/` when it is drafted. Order reflects dependencies, not commitment.

| Status | Meaning |
| --- | --- |
| `decided` | Scope agreed, ready to draft. |
| `preliminary` | Topic identified. Scope, sequencing and acceptance cases still to refine. |

| Design coverage | Meaning |
| --- | --- |
| `none` | `DESIGN.md` defines the pattern in words only. No reference screen exists. |
| `partial` | A Stitch reference screen exists for part of the surface, with mock content that must not be copied. |
| `covered` | A reference screen exists and matches the product scope. Only `nature-overhaul` reaches this level, with its approved mockups. |

| # | Propose | Status | Depends on | Design coverage | Scope |
| --- | --- | --- | --- | --- | --- |
| 01 | Member identity and routine-based strength logging | `decided` | none | `partial` | Register, verify email, sign in/out, reset password; onboarding; Hoy/Entreno/Progreso navigation and Ajustes; routines; one autosaved draft per member with conflict handling; completion rules; History; weekly Progress (sessions and volume). One propose and one deliver. |
| 02 | Google OAuth | `preliminary` | 01 | `none` | Google sign-in and explicit linking to an existing account. Settle the callback for the Compose environment. |
| 03 | Strength logging from scratch | `preliminary` | 01 | `none` | Start a strength session without a routine. |
| 04 | Custom exercises | `preliminary` | 01 | `none` | Member-owned exercises usable in routines and sessions. |
| 05 | Routine archive and deletion | `preliminary` | 01 | `none` | Routine lifecycle that preserves session history. Includes duplicate. |
| 06 | Edit completed sessions | `preliminary` | 01 | `none` | Correct a saved session and update derived metrics. |
| 07 | Manual cardio | `preliminary` | 01 | `none` | Session type, duration, optional distance and heart rate, History, cardio metrics. |
| 08 | Extended progress | `preliminary` | 01 (07 for cardio metrics) | `none` | Personal records, training streaks, body measurements. Split to define as specified. |
| 09 | Seeded plans and entitlements | `preliminary` | 01 | `partial` | Demo plans and server-side access rules, before the first plan-gated feature. Skipped on the demo path: an environment flag stands in (see Demo path). |
| 10 | Nutrition tracking | `preliminary` | 01 | `none` | Manual foods, recipes, meals. Refine historical calculations; stage Open Food Facts and barcode scanning. 10a is drafted as `10a-nutrition-minimum`. |
| 11 | Imports (Hevy) | `preliminary` | 01, 09 | `partial` | Preview, confirmation, provenance, revert. Resolve when monthly quota is consumed before drafting. |
| 12 | Supervised AI | `preliminary` | 09, 10 | `partial` | Recipe extraction and contextual assistance with member review. Split to define as specified. 12b and 12c, reduced, are drafted as `12bc-ai-assistant-minimum`; 12a is skipped. |
| 13 | Professional collaboration | `preliminary` | 01, 09 | `none` | Invitation, scoped access, revocation. Routine assignment and nutrition-target proposals as separate proposes. |
| 14 | Comunidad | `preliminary` | 01 | `partial` | Opt-in visibility, blocking, reporting, portability before enabling public profiles. |
| 15 | Portability | `preliminary` | grows with each domain | `partial` | Member data export and account deletion as supported data domains grow. |
| — | Visual overhaul and weight goal (`nature-overhaul`, v0.10.0) | `decided` | v0.9.2 delivered | `covered` | `DESIGN.md` v3.0 applied to every screen through shared `app/ui/` components, own SVG charts, two-value theme kept in a cookie, error pages; Hoy with Entreno, Nutrición and Progreso cards; one optional weight goal in Progreso > Cuerpo. One propose and one deliver. See [nature-overhaul](#nature-overhaul-visual-overhaul-and-weight-goal). |

Dependencies are my reading of the backlog (for example, Imports needs entitlements for the monthly quota). Adjust them when drafting.

## Demo path (decided 2026-12-08)

Goal: reach a demonstrable chat and AI-assisted training and nutrition processes quickly. Propose 01 is delivered (release v0.1.0, on `develop`). Two proposes, each with its own deliver, replace the full order; proposes 02 to 09 and 11 to 15 are skipped on purpose and stay `preliminary`.

| REF | Covers | Depends on | Notes |
| --- | --- | --- | --- |
| `10a-nutrition-minimum` | Stage 10a without copy previous day: manual foods, meal labels, day view, quick entry; Nutrición as the fourth tab. Also a first web task that fixes the two intermittent web tests and pins Node 24. | 01 delivered | Out: recipes (10b), targets (10c), Open Food Facts (10d), barcodes (10e). |
| `12bc-ai-assistant-minimum` | 12b and 12c reduced: `ai` module, fake provider, read-only chat with date range and sources, two supervised actions (log meal, create routine), conversations kept 90 days. | 10a delivered | Frozen only after 10a is delivered. |

Recorded deviations:

- **09 is not implemented.** The 12 requirement to block free members is replaced by `FITOS_AI_ASSISTANT_ENABLED` (default `false`).
- **AI order is inverted.** `docs/ai/implementation-checklist.md` puts recipe extraction first; here the assistant comes first and 12a is skipped because it needs recipes (10b) and image operations.
- **Design gates are reduced.** Instead of one concept per screen, the demo path requires three concepts that reuse the shell patterns: Día, add food and chat with an action card. Other screens are drawn inside them.

## Design workstream (cross-cutting)

### What exists

- [`DESIGN.md`](../DESIGN.md) (Mineral Wellness v2.0): tokens, contrast measurements, typography, shell, components, screen patterns and the stability contract. It is the contract; it is detailed and internally consistent.
- `input_discovery/stitch_fitos_wellness_hub/`: Google Stitch exports with `code.html` (Tailwind token blocks) and `screen.png`. Four screens in light and dark: dashboard, importer, nutrition with assistant, privacy. `DESIGN.md` marks `nocturnal_mineral` and `dashboard_general_mineral_wellness_limpio_2` as superseded (bright-mint dark palette).
- Per-tab content models (`entreno-tab.md`, `progreso-tab.md`, `nutricion-tab.md`, `hoy-dashboard.md`, `member-global-surfaces.md`, `professional-tabs.md`), each with a cross-app table that names what to take and what to avoid from Hevy, Strong, MacroFactor, Happy Scale, Apple Health and others. These are written comparisons; they carry no screenshots.
- `docs/design/concepts/` is empty and `DESIGN.md` declares `generatedConcepts: []`.

### The gap

The Stitch set depicts a clinical performance dashboard (HRV, TSS, CGM, electrolytes, "FitOS Engine v2.4"). `DESIGN.md` forbids implementing that content, so what remains is look and feel only. None of the screens that propose 01 builds has a visual reference:

| Propose 01 surface | Reference screen | Pattern in `DESIGN.md` |
| --- | --- | --- |
| Sign in, register, check-your-email | mobile concept in `docs/design/concepts/01` | one line in `information-architecture.md` |
| Forgot and reset password | none | one line in `information-architecture.md` |
| Onboarding | none | one line |
| Hoy (reduced) and its empty state | the dashboard is the closest, with clinical content | "Screen Patterns 1", detailed |
| Entreno: hero, Rutinas, Sesiones | Rutinas segment, light and dark, mobile in `docs/design/concepts/01`; Sesiones none | "Screen Patterns 2", detailed; ASCII sketch in `entreno-tab.md` |
| Routine editor and exercise picker | none | `entreno-tab.md` |
| Session logger (hardest screen) | mobile concepts in `docs/design/concepts/01`: light, dark, version conflict, finish summary | ASCII sketch in `entreno-tab.md` |
| Session detail and History | none | `entreno-tab.md` |
| Progreso, weekly figures | none | ASCII sketch in `progreso-tab.md` |
| Ajustes index and Preferencias | privacy screens are the closest | `member-global-surfaces.md` |
| Shell: sidebar, icon rail, bottom bar | all Stitch screens (desktop only) | "Layout", detailed; no mobile screen exists |

The token layer is settled, but composition is untested on the surfaces the first delivery needs: mobile has no reference at all, and the logger is judged by thumb ergonomics that a markdown sketch cannot show. What has not been seen is how a set row, an empty state or the bottom bar actually looks in Newsreader and Geist at 390 px.

### Reference sources the harness can reach

| Source | What it gives | Access | Limits |
| --- | --- | --- | --- |
| Local `DESIGN.md` and Stitch `code.html` and `screen.png` | Authoritative tokens and the look of the four reference screens | Read directly; PNGs are viewable | Mock content is out of scope; desktop only |
| Local tab content models | Jobs, take/avoid tables, mobile behavior per screen | Read directly | Words, not images |
| Web search and page fetch | App-store listings, vendor feature pages, reviews, UX articles, platform guidelines (Apple HIG, Material 3), font and library documentation | Available this session (a search for Hevy/Strong logger patterns returned results) | Mostly vendor pages and store listings. No formal UX case study found for the logger. Images are not analyzed. Aggregators such as Mobbin or Dribbble may be login-walled or blocked |
| Embedded or Chrome browser | Real rendering and screenshots of public sites and of our own Next.js app | Skills exist for both; not tested here | Needs the browser tools enabled |
| Figma and Canva connectors | Reference files, team libraries, hand-off | Listed as installed but unauthenticated | Unavailable until Igor authorizes them in claude.ai settings |
| Artifact tool (Design or Slides type) | Generated concept screens at 390, 768 and 1280 px in both themes, built from the real tokens | Available | Generated, not researched. Needs review against the stability contract |
| `DesignSync` | Sync a component library with a claude.ai/design project | Loaded | Standalone Claude Design closes 2026-12-14. Not needed for this |

The most useful inputs are the concept screens we can generate and the research on how logging apps solve the one-handed set row. Both feed `docs/design/concepts/` and the `generatedConcepts` field.

### Design gates per propose

A propose that adds a screen does not close its plan until:

1. Each new screen has a concept at 390 px and 1280 px in light and dark, saved under `docs/design/concepts/<propose>/` and listed in `DESIGN.md` `designAssets.generatedConcepts`.
2. Each concept uses semantic tokens only and passes the "Do and Don't" list in `DESIGN.md`.
3. Empty, loading, error and saved states are shown, not just the happy path.
4. Spanish copy is drafted at final length, since long labels wrap rather than truncate.
5. Any deviation from `DESIGN.md` is a changelog entry or a versioned decision, not a feature-level exception.

### Option to settle

Design for propose 01 can run as its first feature (T01: tokens, base components, shell, three concept screens) or as a separate propose 00 ahead of it. The first keeps one propose and one deliver, as the backlog states. The second isolates design risk but adds a delivery with no member-visible behavior. This document assumes the first.

## 01 Member identity and routine-based strength logging

`decided` · depends on none · design coverage `none`

### Outcome

A person can create an account and finish a strength session from a routine. The session shows in History and in the weekly figures of Progreso. It is the thinnest slice that crosses authentication, navigation, one training write path and one read model.

### In scope

**Identity**
- Register with email and password. Verify email by single-use link (Mailpit locally). Sign in, sign out, forgot and reset password.
- Password minimum 12 characters, no composition rules. Login limited to 5 attempts per minute per IP and email, with generic errors. Reset and verification tokens are single-use, hashed and short-lived (`release-readiness.md` 2.1).
- Session cookies `HttpOnly`, `SameSite=Lax`. Reset revokes existing sessions.
- Onboarding after verification: display name, then Hoy. Defaults `Europe/Madrid`, kg, `es-ES`, light theme.
- Ajustes limited to Perfil (display name, timezone, units), Preferencias (theme), Seguridad (password, sessions) and Datos y privacidad entry points that the deliver can honestly mark as not yet available.

**Navigation**
- Authenticated shell: sidebar at 1024 px and above, icon rail at 768–1023 px, bottom bar below 768 px.
- Hoy, Entreno and Progreso, with Ajustes opened from the profile.
- Each tab keeps its own stack and scroll. In-tab state is URL-addressable (`?segmento=rutinas|sesiones`, `?rango=`).

**Routines**
- Create and edit a routine from a seeded strength-exercise catalog. Name, ordered exercises, target sets and reps, optional notes.
- Edits apply to sessions started afterwards. Existing sessions keep their exercises and sets.

**Session logging**
- Start a session from a routine. Set rows with weight, reps and a completion check. "Última vez" reference from the latest session with the same exercise. Add set copies the previous set. Reorder and remove exercises, add one mid-session.
- One autosaved draft per member, resumable on another device. A save of an outdated version keeps the saved one, alerts the member, keeps their unsaved input on screen and offers to load the latest.
- Completion requires at least one completed set, each with positive reps and a load of zero or more. Zero-load sets add zero volume.
- Finish summary: duration, sets, volume.

**History and Progreso**
- Completed sessions list and detail. Delete with confirmation; figures update.
- Progreso shows completed strength sessions and total volume for the current week, Monday to Sunday in the member's timezone. Volume is the sum of load × reps for completed sets.

### Out of scope

Google OAuth (02), sessions without a routine (03), custom exercises (04), routine archive and delete (05), editing a saved session (06), cardio (07), personal records, streaks and body measurements (08), plans (09), nutrition (10), imports (11), AI (12), professionals (13), social (14), export and deletion (15). No rest timer, supersets, RPE or 1RM (`entreno-tab.md`).

### Screens and routes

| Area | Screens |
| --- | --- |
| Auth | Sign in, register, check-your-email, verification result, forgot password, reset password |
| Onboarding | Display name |
| Hoy | Header, Entreno and Progreso tiles, today timeline, empty state |
| Entreno | Hero (continue or start routine), week summary, Rutinas, Sesiones |
| Rutinas | List, detail, editor (`/app/entreno/rutinas/nueva`, `/app/entreno/rutinas/[id]/editar`), exercise picker |
| Sesiones | Logger (`/app/entreno/sesiones/nueva`, `/app/entreno/sesiones/[id]`), finish summary, detail |
| Progreso | Entreno segment with weekly sessions and volume |
| Ajustes | Index, Perfil, Preferencias, Seguridad |

### Candidate features and sprints

| Feature | Content | Repos |
| --- | --- | --- |
| T01 | Design foundation: tokens, base components, shell, concept screens | web, docs |
| T02 | Identity: register, verify, sign in/out, reset, session handling | backend, web, infra (Mailpit) |
| T03 | Onboarding and Ajustes (Perfil, Preferencias, Seguridad) | backend, web |
| T04 | Exercise catalog seed and routines | backend, web |
| T05 | Session draft: autosave, resume, conflict handling | backend, web |
| T06 | Logger UI, completion rules, finish summary | web, backend |
| T07 | History: list, detail, delete | backend, web |
| T08 | Progreso weekly figures and Hoy reduced | backend, web |

### Open questions

1. **Navigation tabs.** Settled: three tabs (Hoy, Entreno, Progreso). Nutrición joins with propose 10, with no placeholder. Recorded in `information-architecture.md` and `DESIGN.md` v2.1; the concepts show three.
2. **Onboarding fields.** Settled: one step, display name only. Timezone is proposed from the browser with `Europe/Madrid` as fallback; kg and light theme by default; all editable in Ajustes. Recorded in `information-architecture.md` and `proposal-backlog.md`. Add a case for an invalid or missing browser zone.
3. **Hoy scope.** Settled: minimal Hoy. Header without streak badge, Entreno and Progreso tiles, today timeline with sessions, and an empty state with the shortcut "Crear tu primera rutina". No week strip, pulse or customization. Recorded in `hoy-dashboard.md`, "Delivery staging: propose 01". Needs a concept.
4. **Weekly session target.** Settled: deferred to 08b with the streak. Propose 01 shows sessions and volume with no target. Recorded in `entreno-tab.md`, "Delivery staging: propose 01".
5. **Entreno hero.** Settled: three states (continue draft, start most recent routine, create first routine), no "Entreno libre". Recorded in `entreno-tab.md`, "Delivery staging: propose 01". The empty-state hero has no concept yet.
6. **Routine overflow menu.** Settled: edit only in 01, with no overflow menu. Duplicate, archive and delete go to 05. Recorded in `entreno-tab.md`, "Delivery staging: propose 01".
7. **Draft conflict UX.** Settled in `entreno-tab.md`: unsaved input stays on screen, Terminar is disabled until the member loads the latest version, and loading keeps the unsaved input as a read-only list. The concept for the state before loading exists; the state after loading still needs one, and the banner copy must be corrected.
8. **Seed catalog.** Settled: about 60 strength exercises, Spanish names with a stable English `slug`, muscle group and equipment stored but not shown; the product owner reviews the list before the migration. Recorded in `entreno-tab.md`, "Delivery staging: propose 01".
9. **Units.** Settled by the backlog: the kg/lb toggle is in 01 (Ajustes > Perfil), kg by default, metric storage. Recorded in `entreno-tab.md`.
10. **Timezone.** Settled: weeks and dates are derived at read time from UTC and the current zone; changing the zone recalculates history and Ajustes warns before saving. Recorded in `entreno-tab.md`. Add a case for a session near a Monday boundary after a zone change.

### Decisions already settled for 01

Settled with the product owner on 2026-12-06 and written into the documents below. A propose draft should read them as decided and not ask them again.

| Decision | Recorded in |
| --- | --- |
| Logger hides the bottom bar while a draft; finished-session detail keeps it | `entreno-tab.md`, `information-architecture.md`, `DESIGN.md` v2.1 |
| Starting a routine with a draft opens a sheet: continue, discard and start, cancel | `entreno-tab.md` |
| Stale save: Terminar disabled until the latest version is loaded; unsaved input kept as a read-only list | `entreno-tab.md` |
| No weight/reps steppers; numeric keypad and copy-previous-set | `entreno-tab.md`, `information-architecture.md` |
| Three tabs (Hoy, Entreno, Progreso); Nutrición joins with propose 10 | `information-architecture.md`, `DESIGN.md` v2.1 |
| Onboarding asks only the display name; timezone from the browser | `information-architecture.md`, `proposal-backlog.md` |
| Minimal Hoy: header, Entreno and Progreso tiles, today timeline, empty-state shortcut | `hoy-dashboard.md` |
| Weekly session target deferred to 08b with the streak | `entreno-tab.md` |
| Hero with three states, no free session | `entreno-tab.md` |
| Routines only have Editar; duplicate, archive and delete go to 05 | `entreno-tab.md` |
| Seed catalog: about 60 exercises, Spanish names, English slug | `entreno-tab.md` |
| kg/lb toggle in 01 | `entreno-tab.md` |
| Timezone change recalculates weeks at read time | `entreno-tab.md` |

Concept screens for propose 01 are in `docs/design/concepts/01/`.

Instruction for the `propose` skill:

> Read this section and the documents it links. These decisions are settled; do not ask them again, and record them in `decisions.md`. Ask only what is still missing.

### Acceptance journey

From a clean local environment, register and verify an account, complete onboarding, create a routine, log and finish a strength session, and verify its detail in History and its contribution to the weekly figures in Progreso.

Cases to write as Given/When/Then:
- Register with an existing email gives a generic response and no account enumeration.
- An expired or used verification link shows a recoverable state.
- Sixth login attempt in a minute is limited.
- Reset revokes other sessions.
- Draft saved on device A is resumed on device B.
- Device A saves a stale version: saved version kept, input preserved, load-latest offered.
- A set with zero reps blocks completion; a zero-kg set completes and adds zero volume.
- Pending sets never reach History or Progreso.
- Deleting a session updates both weekly figures.
- Editing a routine does not change a finished session.
- A session at 23:30 on Sunday in `Europe/Madrid` lands in that week, not the next.

### Design

- **Reference:** Stitch dashboard for shell and card look (desktop only); `DESIGN.md` for everything else.
- **Concepts required before the plan closes:** auth set (sign in, register, check-your-email), onboarding, Hoy empty state, Entreno home, routine editor, session logger (mobile first, with the conflict state), session detail, Progreso Entreno segment, Ajustes index. Light and dark at 390 and 1280 px; tablet rail at 768 px for the shell only.
- **Logger is the risk.** The five-second set, large touch targets, numeric keypad, sticky finish above the bottom bar, no rest timer and no reserved space for one. Research how Hevy, Strong and Setgraph place weight, reps and the completion check on one line at 390 px, then adapt to Geist tabular figures and the 44 px target rule.
- **Hevy and Strong patterns to take:** previous-set reference, copy-previous on add set, one-screen logging. **Avoid:** rest timer, set-type toggles, social feed (`entreno-tab.md`).
- **Tokens check:** sage fill with white text on action buttons in light, dark text on sage in dark. Terracotta is attention, never error.

### Risks

Oversized for one propose. If the plan balloons, the fallback split is identity and shell (T01–T03) against routines and logging (T04–T08), keeping one deliver. The conflict handling and the draft model are the technical risk; the logger is the design risk.

## 02 Google OAuth

`preliminary` · depends on 01 · design coverage `none`

### Outcome

A member signs in with Google, or links Google to an existing email account explicitly.

### Scope to settle

- State and PKCE; linking requires a verified matching email; no silent merge of two accounts.
- Callback URL in the Compose environment, behind Caddy (`localhost` versus a trusted local HTTPS host). Production consent-screen and verification evidence is a release gate, not part of this propose.
- Link and unlink from Ajustes > Seguridad. Unlinking must not leave an account with no sign-in method.
- Sign-in with Google for an email that already has a password account: show the explicit link flow, never an automatic one.
- Dual-role (member and professional) people use two accounts in the MVP; confirm the OAuth identity maps to one.

### Cases to write

Google-first account; password account later linked; unverified Google email refused; unlink with no password set blocked; link attempt with a different verified email; revoked Google session after password reset.

### Open questions

Does Google sign-in skip email verification (Google already verified it)? What happens when a Google account's email changes? Local callback strategy for phone demos.

### Design

Google button on sign in and register, link and unlink rows in Seguridad, error states for refused linking. Google's branding rules constrain the button; take them from Google's identity guidelines (web fetch) and keep the rest in tokens. Concept needed: the auth set from 01 with the button added, and the Seguridad row.

## 03 Strength logging from scratch

`preliminary` · depends on 01 · design coverage `none`

### Outcome

Start a strength session with no routine and add exercises as you go.

### Scope to settle

- Entry from the Entreno hero ("Entreno libre") and from the empty state.
- Session name: default from date or exercise, editable.
- The exercise picker is the same full-screen search used by the routine editor.
- Can the member save the finished session as a routine? Useful, but it widens scope; decide here or defer.
- Draft rules do not change: one active draft per member, same conflict handling.

### Cases to write

Start empty, add three exercises, finish; discard confirmation; resume after reload; add the same exercise twice (allowed, flagged as in the routine editor).

### Design

Mostly reuses the 01 logger. New: the empty logger state before any exercise, and the hero's third mode. Concept needed for those two states only.

## 04 Custom exercises

`preliminary` · depends on 01 · design coverage `none`

### Outcome

A member creates exercises that appear in their library, routines and sessions.

### Scope to settle

- Fields: name, type (strength in this propose; cardio arrives with 07), optional muscle group and equipment.
- Name uniqueness within the member's library and against the seeded catalog; behavior on a near-duplicate.
- Visibility: member-only, never editable by others, never shared through a professional template without an explicit snapshot (13).
- Edit and delete: renaming must not rewrite past sessions' meaning; delete is blocked or archive-only when sessions reference it.
- Exercise detail page (history summary, latest performance) and entry points (picker, library link in Rutinas).
- Alias management is for imports (11); leave the model ready.

### Cases to write

Create and use in a routine; rename after use; delete while referenced; duplicate name; custom exercise survives routine deletion.

### Design

Create-exercise sheet from inside the picker (so the flow isn't interrupted), exercise library list, exercise detail. Concept needed for the sheet at 390 px.

## 05 Routine archive and deletion

`preliminary` · depends on 01 · design coverage `none`

### Outcome

A routine can leave the active list without losing the sessions performed from it.

### Scope to settle

- Archive (reversible, read-only until restored) versus delete (confirmed, irreversible). The spec lists both plus duplicate.
- Delete confirmation says that past sessions are not deleted. Sessions keep the routine name as a snapshot.
- A draft started from a routine that is then archived or deleted continues.
- Archived routines link and restore flow; sort order (unarchived first, then last performed, then name).
- Duplicate ships here (settled in 01: routines have only Editar). Define the copy's name and what it inherits.

### Cases to write

Archive then restore; delete with history; delete with an active draft; archived routine cannot start a session; History shows the routine name after deletion.

### Design

Overflow menu, archived list, destructive confirmation sheet (never a bare icon). Covered by the generic patterns in `DESIGN.md`; one concept for the confirmation and the archived list.

## 06 Edit completed sessions

`preliminary` · depends on 01 · design coverage `none`

### Outcome

A member corrects a saved session and every derived figure follows.

### Scope to settle

- Editable fields: set weight, reps, completion, add and remove sets and exercises, notes. Session date and duration: decide.
- Recalculation of volume in History, Progreso and, later, records and streaks (08).
- Does an edit leave an audit entry? The audit trail is a later propose (15), but the model should not block it.
- Concurrent edit from two devices uses the same stale-version rule as drafts.
- Completion rules apply again on save.

### Cases to write

Edit a weight and see weekly volume change; remove the only completed set blocked; edit while another device deletes the session; edit across a week boundary moves the figures.

### Design

Edit mode of session detail: the logger layout reused, with a clear saved-versus-editing state. Concept needed.

## 07 Manual cardio

`preliminary` · depends on 01 · design coverage `none`

### Outcome

Log a cardio session by hand and see it in History and in cardio metrics.

### Scope to settle

- Activity types: run, walk, cycle, row, other. Duration required; distance and average heart rate optional; notes. No calorie estimate.
- A session is strength or cardio, never both.
- Cardio exercises in the catalog (extends 04's type field).
- History row for cardio: duration and distance instead of volume.
- Progreso: the volume stays strength only and never switches; cardio has its own block (decided in 07, D07 and D20).
- Weekly session target counts cardio sessions; confirm.

### Cases to write

Log a 5 km run; omit distance; heart rate out of range; mixed week of strength and cardio shows both in the weekly count; Progreso switch rule.

### Design

Cardio logger form, History row variant, Progreso copy for the switch. Concept needed for the form (large numeric inputs, `inputmode`, duration entry).

## 08 Extended progress

`preliminary` · depends on 01 (07 for cardio metrics) · design coverage `none`

### Outcome

Records, training streaks and body measurements in Progreso.

### Likely split

| Part | Content | Depends on |
| --- | --- | --- |
| 08a Body measurements | Add, edit, delete weight and optional waist; one per date; weight trend; waist chart | 01 |
| 08b Records and streaks | Weekly session target (default 3, locked per week, edited in Entreno), heaviest set per exercise, best session volume, longest streak, streak badge in Hoy | 01 |
| 08c Range and cardio | 7/30/90 range unlock, cardio metrics | 07 |

### Scope to settle

- Trend: 7-day moving average with a 14-day fallback; no trend from two points; method stated in plain language. Hoy shows a simple 14-day delta, not the same calculation.
- Waist is its own chart in cm, only with three or more measurements in range; never a dual axis with kg.
- No weight goal, no predictions, no body fat, no composite score (`progreso-tab.md`). Later, `nature-overhaul` (v0.10.0) adds one optional weight goal; predictions, goal-date projections and expected-progress bands stay out.
- Records are computed at read time, ties broken by reps then date; no estimated 1RM and no badges.
- Streak is weeks only, locked target per week, no flame, no countdown, no loss-pressure copy.
- Range starts at 7 days; 30 and 90 unlock with history and 30 becomes the default once available.
- Every chart has a text summary and a table alternative. Missing data is "sin registro".

### Cases to write

Trend appears at the third point and not before; edit a measurement and see the trend change; delete the best session and see the record fall back; target change mid-week applies next Monday; range unlocks at 30 days of history.

### Design

The most chart-heavy propose. Reference: `DESIGN.md` data-viz scale (four series maximum, direct labels) and the Stitch chart styling, which is the nearest thing to a chart reference. Research Happy Scale and MacroFactor for smoothed weight trends, and Apple Health for the range and summary pattern. Check the chart palette against the contrast table. Concept needed: Cuerpo hero and chart, add-measurement sheet, Entreno segment with records, range sheet, and the accessible-table state.

## 09 Seeded plans and entitlements

`preliminary` · depends on 01 · design coverage `partial`

### Outcome

Server-side access rules exist before the first plan-gated feature, with demo plans visible in Ajustes.

### Scope to settle

- Plans: `member_free`, `member_pro`, `pro_coach`. Seeded subscriptions, no checkout, no prices, labeled "Plan de demostración — sin cobro".
- Entitlements resolved on the server for every gated operation; client plan values are never trusted.
- Coach benefit: a member with an active relationship to a `pro_coach` in active or grace state gets `member_pro` entitlements. Grace is 14 days. The coach-benefit path itself belongs to 13; this propose provides the resolver.
- How a demo member is switched to pro (seed script, not UI).
- Import allowance counters (3 batches or 5,000 rows per calendar month) are defined here and consumed by 11.
- Export, deletion and access to recorded data are never gated.

### Cases to write

Free member blocked from a pro operation by the server even with a forged claim; pro member allowed; lapsed coach plan falls to free after grace; allowance window boundary at month start in the member's timezone.

### Design

Ajustes > Plan screen and the upgrade explanation. The privacy Stitch screens are the closest card layout. Avoid dead ends: every gate shows an explanation, never a blank state. Concept needed for Plan and one gated-feature state.

## 10 Nutrition tracking

`preliminary` · depends on 01 · design coverage `none`

### Outcome

A member logs foods, recipes and meals and sees day totals against an optional target.

### Likely stages

| Stage | Content |
| --- | --- |
| 10a | Manual foods, meal labels, day view, quick entry, copy previous day |
| 10b | Recipes: editor, per-serving macros, snapshots |
| 10c | Target: self-set, history; professional proposals wait for 13 |
| 10d | Open Food Facts search and attribution (ODbL) |
| 10e | Barcode scanning on the device, typed fallback |

### Scope to settle

- Entries are snapshots; later food or recipe edits never rewrite history.
- Deterministic macro calculation; recipe cannot save with an ingredient missing required macros. No cooking-loss or yield factors.
- Meal labels: default four, maximum eight, a label with entries cannot be removed.
- Day totals, timezone handling, future dates read-only.
- Quick entry is badged and cannot become an ingredient.
- Open Food Facts: incomplete data labeled, local corrected copy instead of in-place edits, attribution.
- Barcode: decoding on device, only digits sent; camera needs HTTPS or localhost, so a trusted local HTTPS path (for example mkcert) is needed for phone demos.
- Manual targets only; no Mifflin-St Jeor.
- Fiber optional. Micronutrients out.

### Cases to write

Edit a food after logging and see the old entry unchanged; recipe total from three ingredients; delete a meal label with entries blocked; quick entry coherence warning; scan denied falls back to typing.

### Design

Reference: the Stitch nutrition screen is the nearest and carries clinical content (AI prescription, electrolytes) that must not be copied. Keep only the card look and the macro summary idea. Research MacroFactor, Cronometer and MyFitnessPal for the diary and quick-add pattern, and Yazio for a Spanish-market baseline. Concept needed: Día with date strip and pinned summary, food search, add-food sheet, quick entry, recipe editor, Objetivo, empty states. The macro summary is the one place four numbers sit together; check it against the 44 px and tabular-numeral rules.

## 11 Imports (Hevy)

`preliminary` · depends on 01, 09 · design coverage `partial`

### Outcome

A member brings a Hevy export in with a preview, explicit confirmation, provenance and a safe revert.

### Scope to settle

- Format: Hevy CSV export; versioned fixture and parser version recorded on the batch. Synthetic fixtures are a known risk (`risks-and-release-blockers.md`): obtain a real export before drafting.
- Pipeline: parse, normalize names, units and timezones, detect duplicates and low-confidence fields, preview, confirm, import atomically.
- Allowance is checked in the transaction that creates the batch. Open question from the backlog: is it consumed on confirmation (the global-surfaces spec says confirmation) or on upload? Settle once, in both documents.
- Exercise alias mapping with provenance (`Bench Press` from Hevy to the canonical exercise). Relies on 04's model.
- Duplicate handling: skip, replace or keep both, never silent.
- Imported sessions are editable and keep their badge. Revert preserves edited sessions as `reverted_with_local_changes` and lists them.
- Source files are private and deleted with the batch or after a retention window.
- No provider connection, OAuth or background sync. No AI.
- Units: imperial converted to metric, original preserved in provenance.

### Cases to write

Clean import; duplicates; unknown exercise name mapped by the member; allowance exceeded blocks confirmation without discarding the file; revert with and without local edits; weekly figures recompute after revert; atomic failure leaves nothing behind.

### Design

Reference: Stitch importer in both themes is the closest match to any propose here. `DESIGN.md` "Import review" gives two columns on desktop and a sticky confirm bar on mobile, with confidence labels `Alta`, `Media`, `Baja`, `Revisar`. Take layout and look; drop the multi-source sync content. Concept still needed for mobile review, duplicates grouping, revert explanation and the exhausted-allowance state.

## 12 Supervised AI

`preliminary` · depends on 09, 10 · design coverage `partial`

### Likely split

| Part | Content |
| --- | --- |
| 12a Recipe extraction | Pro-only; produces a prefilled recipe in the editor with confidence flags |
| 12b Assistant | Read-only answers over the member's data with sources |
| 12c Supervised actions | Proposals for logging a meal, creating a routine, or adjusting a target; Revisar and Descartar |

### Scope to settle

- Provider boundary, image operations and grounded-assistant rules already exist in `docs/ai/`; read them before drafting.
- Same authorization layer as the app; scope resolved on every tool call.
- Writes never happen without confirmation: Revisar opens the owning screen prefilled and the save there is the acceptance.
- Refuses medical interpretation. States missing data; never invents values.
- Free members see the feature explanation with the input disabled, not hidden.
- Degradation: outage, quota or malformed output shows an inline state and never blocks the app.
- History kept 90 days after the last message, then hard-deleted with an expiry audit event.
- Extracted recipe images: retention and deletion rules.

### Cases to write

Free member gated; answer cites range and sources; missing data stated; proposal discarded writes nothing; malformed output discarded; out-of-scope request denied without leaking; conversation deleted after 90 days.

### Design

Reference: the Stitch nutrition and assistant screens, with an "IA prescription" card to avoid. Keep the scope statement, suggested-question chips, answer with data range, and supervised action card. Research how Notion AI shows proposed edits and how ChatGPT-style apps cite sources. Concept needed: conversation, action card, gated state, degraded state, and the recipe-extraction review with confidence.

## 13 Professional collaboration

`preliminary` · depends on 01, 09 · design coverage `none`

### Likely split

| Part | Content |
| --- | --- |
| 13a Invitation and grants | Member invites by email; scopes `training`, `nutrition`, `progress`; accept, decline, expire (7 days), revoke |
| 13b Professional shell | Clientes, Invitaciones, Perfil; Plantillas for trainers; client detail limited by grant |
| 13c Routine assignment | Trainer templates; snapshot into the member's account with provenance |
| 13d Nutrition target proposal | One pending proposal per member; accept, override or reject |

### Scope to settle

- Backend resolves actor, relationship and scope on every request; ungranted tabs are absent from the DOM, not hidden.
- Revocation takes effect on the next request; member data and copies remain.
- Active-client cap of 20 checked on acceptance; grace behavior for a lapsed coach plan.
- No search or directory of members; invitation bound to the invited email.
- Professionals cannot edit, export or bulk-download member data; no chat.
- Dual-role people use two accounts.
- Audit events for reads, assignments, proposals and endings.
- 13c and 13d depend on 10 for nutrition; 13c needs 04's snapshot behavior.

### Cases to write

Grant, read, revoke, next request denied; ungranted tab returns safe not-found; assignment creates a member-owned copy; trainer edits template later and the copy is unchanged; second pending proposal rejected; cap reached; deleted member ends the relationship first.

### Design

No reference. `DESIGN.md` requires the same visual system as the member surface, not a clinical skin. Research Trainerize and TrueCoach for the client list and assignment flow, and keep their coach dashboards out. Concept needed: Clientes table with detail panel at 1280 px and stacked rows at 390 px, client detail with scoped tabs, template editor, assign flow, invitation rows, relationship-end confirmation, member-side Profesionales page in Ajustes.

## 14 Comunidad

`preliminary` · depends on 01 · design coverage `partial`

### Outcome

Opt-in friendships and a public profile that exposes only the allowlist.

### Scope to settle

- Private by default for every field. Visibility `private`, `friends`, `public`, per field.
- Allowlist: handle, display name, generated initials avatar, bio, training streak, this week's completed sessions. Enforced on the server. Needs 08b for the streak.
- Mutual friends only; no followers, ranking, feed, comments, messaging.
- Handle rules: lowercase, 3–30 characters, letter first, reserved names, change once per 30 days.
- Block is immediate in both directions; reports are rate-limited, audited and emailed to the operator; no admin console.
- Public route `/u/[handle]` is `noindex`.
- Config-flagged public-profile gate until the legal checklist is met (`release-readiness.md`).
- Account deletion removes profile, friendships and blocks and anonymizes reports.
- Notifications are in-app only, with one unread count on the bell.

### Cases to write

Private profile invisible to a friend; switch to friends; non-friend sees nothing; block removes both profiles; report creates an audit record and an operator email; rate limit on requests; deleted account's reports anonymized.

### Design

Reference: the Stitch privacy screens, for access rows and sage-tint verified states. Social surfaces must reuse the same canvas, cards and scale, with no playful or gamified language. Research BeReal-style friend lists only for what to avoid. Concept needed: friend list (no rank), requests, public profile preview, privacy controls, block and report sheets, the private-profile state, the safe not-found page.

## 15 Portability

`preliminary` · depends on grows with each domain · design coverage `partial`

### Outcome

A member exports everything they own and deletes their account, always available and never gated.

### Scope to settle

- Export format and structure: versioned, with provenance fields; covers each domain that exists at the time. Define a rule so each new propose states its export impact.
- Export includes the member's social graph, reports they filed, and assistant text plus action state once those exist. It excludes reports about the member and operator notes.
- Deletion explains relationship revocation, private-file and conversation deletion, report anonymization and pseudonymized audit retention before confirmation.
- Revokes sessions, ends relationships first, deletes private files.
- Data-subject request process and response target (`release-readiness.md` 1.4).
- Audit trail screen at `/app/ajustes/auditoria`, read-only with filters.

### Cases to write

Export contains every domain with provenance; deletion removes files; professional sees an ended relationship with no data; deleted member's reports anonymized; export available on a free plan with an active coach.

### Design

Reference: Stitch privacy screens, minus the encryption claims. The security model must be described literally (Argon2id, `HttpOnly` cookies, private storage with time-limited access, scoped grants, audit events). Concept needed: Datos y privacidad, export progress and result, deletion confirmation with consequences, audit list.

## nature-overhaul Visual overhaul and weight goal

`decided` · depends on v0.9.2 delivered · design coverage `covered` · release v0.10.0

### Outcome

Every screen redrawn with `DESIGN.md` v3.0 (wood-toned light theme, warm charcoal dark theme, sage and terracotta accents, Fraunces + Figtree, carved and floating surfaces, ring logo), and one optional weight goal in Progreso.

### Scope

- Foundations: tokens split into theme-dependent `tokens.css` and theme-independent `scale.css`; Fraunces and Figtree through `next/font/google`; theme `light|dark` with light default and the last choice in a cookie read before hydration (no flash, no backend change); favicon, `theme-color` per theme and `color-scheme`; error and loading pages in Next and a Caddy `handle_errors` page for 502 and 503 while `/` keeps answering 200.
- Shared components in `app/ui/` with a single `Dialog` on the native `<dialog>`, own SVG charts (value on hover, touch and keyboard; entry animation only without `prefers-reduced-motion`), a `/app/design` catalog page with session and `noindex`, and a test that fails on direct buttons, fields or dialogs outside `app/ui/`.
- Hoy: Entreno (weekly target ring, sessions and volume, streak badge), Nutrición (kcal against the target, remaining kcal and macro meters from `GET /nutrition/day`) and Progreso (latest weight, 14-day change, sparkline, goal) cards, plus today's sessions (`hoy-dashboard.md`).
- Weight goal: `PUT` and `DELETE /body/goal` and `goal` in `GET /progress/body` (`progress-api`); goal line, goal card meter and goal sheet in Progreso > Cuerpo; the demo seed sets one (`progreso-tab.md`).
- Behavior fixes carried by the redesign: assistant proposal card in dark, `SessionGuard`, chat opening at the last message with a fixed composer and Enter to send, «Descartar propuesta» with a confirmation dialog, and sign-out only at the end of Ajustes.

### Out of scope

Plain-text emails stay as they are; no PWA manifest; no professional views; no assistant streaming or suggestions; no range selector (08c); no celebrations; no «Siguiente sesión» card; no goal-date projections, predictions or expected-progress bands.

### Design

Approved mockups for Hoy, Progreso (mobile and desktop, goal sheet and states), the assistant chat and the error pages. Each screen task turns its mockup into a gated concept under `fitos-web/docs/design/concepts/nature-overhaul/`. Delivery pauses for review after Hoy, the pilot screen; the release is one deliver at the end.

## Cross-cutting rules for every propose

- State the export impact, the audit events and the deletion cascade for any new data.
- Every new number has a stated formula, a denominator and an empty state; missing is never zero.
- Every destructive action is confirmed with consequences.
- Every gated feature explains itself; none ends in a blank screen.
- Every screen is tested in both themes and at 390, 768 and 1280 px, at 200% zoom.
