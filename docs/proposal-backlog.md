# FitOS proposal backlog

This backlog tracks product decisions ahead of the [DSDD workflow](dsdd.md).

| Status | Meaning |
| --- | --- |
| `decided` | The product scope is agreed and ready to draft in `propose/`. |
| `preliminary` | The topic is identified. Its scope, sequencing, and acceptance cases still need refinement. |

These statuses describe the backlog. DSDD tracks formal proposal and release status in `propose/` and `release/`.

## First delivery

**Member identity and routine-based strength logging** · `decided`

One `propose` and one `deliver` cover the full journey from creating an account to seeing a completed strength session in History and Progress.

- **Identity.** Register with email and password, verify email, sign in, sign out, and reset the password. Mailpit handles verification and reset emails in local acceptance. After verification, onboarding asks for a display name and opens Today. Defaults are the browser timezone (`Europe/Madrid` when it is missing or invalid), kg, Spanish (`es-ES`), and light theme. Settings lets the member change the timezone, units, and theme.
- **Navigation.** Show Hoy, Entreno, and Progreso. Open Ajustes from the profile.
- **Routines.** Create and edit routines using the initial strength-exercise catalog. Each strength session starts from a routine. Routine edits apply to sessions started after the edit. Existing sessions retain their exercises and recorded sets.
- **Drafts.** Autosave one active draft per member and let the member resume it on another device. If a device attempts to save an outdated version, keep the saved version, alert the member, and preserve their unsaved input on screen while offering to load the latest version.
- **Completion.** Require at least one completed set, each with positive reps and a load of zero or more. Zero-load sets support bodyweight exercises and contribute zero to volume. History and Progress exclude pending sets.
- **History and Progress.** Open completed sessions in History and delete them with confirmation. Show the number of completed strength sessions and total volume for the week, Monday through Sunday in the member's timezone. Volume is the sum of load × reps for completed sets. Deleting a session updates the figures.

**Acceptance journey.** From a clean local environment, register and verify an account, complete onboarding, create a routine, log and finish a strength session, and verify its detail in History and its contribution to the weekly figures in Progress.

## Later proposals

| Topic | Status | Scope to refine |
| --- | --- | --- |
| Google OAuth | `preliminary` | Google sign-in and explicit linking to an existing account. Settle the callback for the Compose environment. |
| Manual cardio | `preliminary` | Session type, duration, optional distance and heart rate, History, and cardio metrics. |
| Strength logging from scratch | `preliminary` | Start a strength session without selecting a routine. |
| Custom exercises | `preliminary` | Create member-owned exercises and use them in routines and sessions. |
| Edit completed sessions | `preliminary` | Correct a saved session and update derived metrics. |
| Routine archive and deletion | `preliminary` | Define routine lifecycle and preserve session history. |
| Extended progress | `preliminary` | Personal records, training streaks, and body measurements. Define the split as these are specified. |
| Seeded plans and entitlements | `preliminary` | Define demo plans and server-side access rules before the first plan-gated feature. |
| Nutrition tracking | `preliminary` | Start with manual foods, recipes, and meals. Refine historical calculations and stage Open Food Facts and barcode scanning. |
| Imports | `preliminary` | Start with a Hevy flow covering preview, confirmation, provenance, and revert. Resolve when monthly quota is consumed before drafting the import spec. |
| Supervised AI | `preliminary` | Recipe extraction and contextual assistance with member review. Define the split as these are specified. |
| Professional collaboration | `preliminary` | Start with invitation, scoped access, and revocation. Refine routine assignment and nutrition-target proposals separately. |
| Comunidad | `preliminary` | Define opt-in visibility, blocking, reporting, and portability before enabling public profiles. |
| Portability | `preliminary` | Member data export and account deletion as the supported data domains grow. |

See the [MVP scope](mvp-scope.md) for each area's broader product scope.

## Demo path (2026-12-08)

To reach a demonstrable chat and AI-assisted processes soon, only two later proposals are drafted next, each with its own deliver: `10a-nutrition-minimum` (manual nutrition) and `12bc-ai-assistant-minimum` (read-only assistant with two supervised actions). Seeded plans and entitlements are skipped and replaced by the environment flag `FITOS_AI_ASSISTANT_ENABLED`; recipe extraction is skipped. The other rows above stay `preliminary`. See [proposes](proposes.md), "Demo path".
