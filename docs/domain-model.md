# Domain Model

## Core Concepts

| Concept | Purpose | Owner |
| --- | --- | --- |
| Account | Authentication identity (email/password or Google). | The person |
| Member | Person who owns wellness data and uses FitOS autonomously. | The person |
| Professional Profile | Trainer or nutritionist profile attached to an account. | The professional |
| Professional Relationship | Invitation-based link between one member and one professional. | Shared record; member controls grants |
| Access Scope | Data domain a professional may access: `training`, `nutrition`, `progress`. | Member |
| Grant | Member authorization for one scope in one relationship. | Member |
| Exercise | Canonical movement or activity. | Shared library |
| Exercise Alias | Source-specific name mapped to a canonical exercise. | Shared library / import provenance |
| Routine | Planned sequence of exercises and target sets. | Member (or professional template before assignment) |
| Routine Assignment | Snapshot of a trainer's routine copied into the member's account. | Member after assignment |
| Session | Performed training occurrence. | Member |
| Session Exercise | Exercise performed inside a session. | Member |
| Set | Performed repetitions and weight inside a session exercise. | Member |
| Body Measurement | Dated weight and optional waist measurement used for progress trends. | Member |
| Weekly Session Target | Effective-dated weekly session goal used for weekly consistency and the streak. | Member |
| Weight Goal | Optional target weight with the starting weight and date stored when it was set; no history. | Member |
| Food | Canonical food item with nutrient data. | Shared library or member-created |
| Food Nutrient | One nutrient amount per basis quantity for a food. | Food record |
| Recipe | Reusable preparation made of ingredients. | Member |
| Recipe Ingredient | Food plus quantity inside a recipe. | Recipe |
| Meal Label | Member-defined meal section name and order, defaulting to Desayuno, Comida, Cena, and Snacks. | Member |
| Meal | Consumption event at a point in time, grouped under a meal label. | Member |
| Meal Item | Snapshot of food, recipe, or quick-entry quantity and macros at logging time. | Member |
| Nutrition Target | Daily energy and macro goal. | Member |
| Import Batch | One file-based import run. | Member |
| Imported Record | One parsed record with payload, mapping, confidence, and status. | Member |
| Intermediate Import Record | Provider-agnostic parser output contract. | Import pipeline |
| Audit Event | Append-only record of security-relevant activity. | Member-visible; system-generated |
| AI Recipe Extraction | Supervised recipe extraction proposal. | Member |
| AI Assistant | Contextual assistant using authorized backend tools. | Member conversation |

The member is always the owner of wellness data. A professional relationship never transfers ownership. A professional's access is a time-bound authorization, not a property right.

## Relationships

- One `Account` maps to one `Member` or one `Professional Profile` in the MVP.
- A `Member` has zero or more `Professional Relationships`; a `Professional` has many member relationships.
- A `Professional Relationship` has one or more `Grants`. Each grant covers exactly one `Access Scope`.
- A `Member` creates many `Routines` and `Sessions`. A `Session` may reference a `Routine`, but remains independent after creation.
- A `Member` records zero or more `Body Measurements`, each with a date and canonical units.
- A `Member` has at most one `Weight Goal`. It can be set only with at least one `Body Measurement`, keeps its start when edited, and takes a new start only when removed and set again; remaining kilograms and progress are computed at read time.
- A `Routine` contains ordered `Routine Items`; each item references a canonical `Exercise` and target sets.
- A `Session` contains ordered `Session Exercises`; each contains `Sets` or cardio metrics.
- An `Exercise` has many `Exercise Aliases`, each scoped to a `Source Provider`.
- A `Member` defines many `Meal Labels`; each `Meal` belongs to one label, and each `Meal` contains `Meal Items`.
- A `Meal Item` references a `Food`, a `Recipe`, or a quick entry with inline macros, but stores a macro snapshot so later library changes do not rewrite history.
- A `Recipe` contains `Recipe Ingredients`; each references a `Food` and a quantity.
- A `Food` has many `Food Nutrients`; each is expressed per basis quantity with a unit.
- A `Member` has zero or more `Nutrition Targets`; at most one is active at a time.
- An `Import Batch` contains `Imported Records`; each may reference one persisted entity (session, meal, or body measurement).
- A `Routine Assignment` creates a member-owned routine snapshot with provenance to the assigning trainer.
- A nutritionist-proposed `Nutrition Target` is a suggestion until the member accepts it; the active target is always member-owned.
- `Audit Events` reference the actor, the affected entity, and the action; they are append-only, except for the account-deletion pseudonymization described below.

## States and Lifecycles

### Professional Relationship

```text
invited ──accept──> active ──revoke──> revoked
   │                   │
   ├──decline──> declined
   └──expire───> expired
```

Rules:

- Invitations expire after 7 days by default.
- Only the invited email or an account linked to it may accept.
- A relationship may be revoked by the member or the professional.
- Revocation of the relationship revokes all its grants immediately.
- Re-inviting the same pair starts a new relationship cycle with new grants; it never restores old grants automatically.

### Grant

```text
active ──revoke──> revoked
```

Rules:

- A grant is created only by the member.
- A grant is checked on every backend operation; it is not trusted from JWT claims alone.
- Revocation takes effect immediately, even if the professional has a valid access token.

### Routine Assignment

```text
assigned ──supersede──> superseded
    └────archive─────> archived
```

Rules:

- Assignment copies the routine into the member's account as a member-owned snapshot.
- An assignment may include a short one-way note. It is not a conversation and cannot
  be replied to inside the professional shell.
- The professional may assign an updated snapshot, which supersedes the previous assignment but does not rewrite the member's historical sessions.
- The member may archive an assigned routine at any time.
- Revocation stops future assignments and updates; the existing member-owned snapshot remains usable.

### Session

```text
in_progress ──complete──> completed ──delete──> deleted
```

Rules:

- A session may be manual or imported.
- A session records what happened, never a plan.
- Imported sessions are `completed` on persistence.
- Deleting a session removes it from statistics and history; audit events remain.
- A session's source and provenance are immutable after creation.

### Import Batch

```text
uploaded ──parse──> parsing ──review──> needs_review ──confirm──> persisted
    │                    │                    │
    └────fail────────────┴────fail───────────┴──revert──> reverted
```

Rules:

- Parsing and confirmation are separate steps. Nothing is persisted before explicit confirmation.
- Confirmation is atomic per batch. A batch either persists its accepted records or remains in review with a failure report.
- Revert deletes entities created by the batch that have not been edited by the member.
- If an imported entity was edited after import, revert keeps the entity, marks the imported record `reverted_with_local_changes`, and reports it. Manual records are never deleted.
- A reverted batch cannot be confirmed again; the member must upload a new batch.

### Imported Record

```text
parsed ──map──> needs_review ──accept──> accepted ──persist──> persisted
   │                 │                    │
   ├──reject─────────┴──reject────────────┴──fail──> failed
   └──revert──────────────────────────────────────> reverted
```

Rules:

- Each record keeps its original payload, original units, external id (if any), mapping, confidence, and validation status.
- A record without a reliable external id must go through duplicate detection and may require review.
- Unknown exercises or foods are not silently discarded; they are flagged for mapping or manual creation.
- Parser mappings are deterministic. AI is not used to map import files.

### AI Recipe Extraction

```text
uploaded ──extract──> processing ──review──> needs_review ──confirm──> persisted
     │                    │                     │
     └────fail────────────┴────fail─────────────┴──discard──> discarded
```

Rules:

- Extraction produces per-field confidence and flags estimated quantities.
- The member must review and confirm before a recipe is created.
- Nutrient values are calculated deterministically after confirmation, not invented by the model.
- The original document reference is retained according to the file-retention policy.

### Nutrition Target

```text
proposed ──accept──> active ──supersede──> superseded
    │                   │
    ├──override──> overridden
    └──reject──> rejected
```

Rules:

- A self-set target becomes active immediately.
- A nutritionist-proposed target is a suggestion until the member accepts it, overrides
  it with their own values, or rejects it.
- An override stores the member's values and marks the proposal `overridden`; only the
  member's resulting target becomes active.
- The member may override an active target at any time.
- Only one target is active per member.

### Moderation Report

```text
open ──action──> actioned
  └──dismiss──> dismissed
```

Rules:

- A report records the reporter, the reported member, a reason, an optional note, a
  timestamp, the reported handle, and a snapshot of the public profile fields visible at
  report time.
- Only the operator changes the state; there is no in-app admin console or admin role in
  the MVP.
- The reporter receives a generic confirmation and is never told the outcome or any action
  taken.
- Reports are retained for 12 months, then purged.
- If either account is deleted, the record keeps the report id, category, timestamps, and
  outcome, and drops member identifiers, the reported handle, the snapshot, and any
  free-text note.
- Reports never affect visibility automatically; only the member or the operator changes a
  profile's state.

## Important Scenarios

### 1. Create a routine and log a manual session

1. Member selects canonical exercises.
2. Member creates a routine with ordered items and target sets.
3. Member starts a session from the routine or from scratch.
4. Member records sets, reps, weight, or cardio metrics.
5. Session is completed and appears in history and progress views.
6. Statistics read only completed, non-deleted sessions.

### 2. Import a Hevy workout history

1. Member uploads a file.
2. System identifies the provider and format.
3. Hevy parser emits `workout_session` intermediate records.
4. Normalizer maps exercises to canonical exercises and aliases.
5. Duplicate detector compares external ids and heuristic fingerprints.
6. Member reviews mappings, low-confidence records, and duplicates.
7. Member confirms; accepted records persist atomically.
8. Batch and record provenance are stored.
9. Member can inspect imported sessions and revert the batch.
10. Revert removes only batch-created entities that were not edited manually.

### 3. Import a Strong or generic file

- Strong follows the same flow with its own adapter.
- Generic CSV/JSON requires a member mapping step: choose record type, map columns/fields, preview, then confirm.
- Unsupported structures fail with a clear message; they are never partially persisted.
- MyFitnessPal nutrition import uses its own adapter and a frozen synthetic fixture; the generic CSV/JSON path covers other nutrition exports.

### 4. Extract a recipe from a document

1. Member uploads a PDF or image.
2. AI adapter returns structured ingredients, quantities, units, instructions, and confidence.
3. System flags missing or estimated fields.
4. Member edits, accepts, or rejects each field.
5. On confirmation, the recipe is created.
6. Nutrients are computed deterministically from ingredients and food data.
7. If a food is unknown, the member selects an existing food or creates one; the model does not fabricate nutrient values.

### 5. Log a body measurement

1. Member records weight and optional waist measurement with a date.
2. System converts to canonical units and preserves the original value/unit in provenance.
3. Measurement appears in the progress trend.
4. Member can edit or delete it; audit records the change.
5. A professional with `progress` scope can read the trend but cannot edit it.

### 6. Log a meal

1. Member searches Open Food Facts or their foods.
2. Member selects a food or recipe and a quantity.
3. System calculates calories and macros and stores a snapshot.
4. Meal appears in daily totals.
5. Editing the meal item recalculates from the referenced source at edit time and records an audit event; the previous snapshot remains in history.

### 7. Invite a professional and grant scopes

1. Member enters the professional's email and selects scopes.
2. System creates an invitation and sends an email.
3. Professional accepts; relationship becomes active.
4. Member sees the active relationship and can change scopes or revoke.
5. Professional sees only the granted scopes.
6. Every professional read or assignment is audited.

### 8. Professional assigns a routine or proposes a target

- Trainer with `training` scope assigns a routine; a member-owned snapshot is created.
- Nutritionist with `nutrition` scope proposes a target; the member accepts, edits, or rejects it.
- Assignment/proposal is blocked if the relevant scope is absent or revoked.
- The member can archive an assigned routine or override a target without losing access to their own history.

### 9. Revoke access

1. Member revokes a grant or the whole relationship.
2. Backend rejects subsequent professional requests immediately.
3. The professional's UI shows the relationship as revoked and hides member data.
4. Member data, assigned routine snapshots, and targets remain intact.
5. Audit event records who revoked what and when.

### 10. Export data

- Export includes the member's own profile, routines, sessions, meals, recipes, foods
  created by the member, targets, import batches, provenance, the social graph
  (friendships, friend requests, blocks, and reports the member filed), and assistant
  conversations as text plus their supervised action state.
- Export is generated as CSV and/or JSON in a downloadable archive.
- Export excludes another member's data, professional credentials, reports about the
  member, operator notes, provider ids, token counts, and cost metadata.

### 11. Delete an account

- Member confirms deletion with a strong confirmation step.
- Active professional relationships are revoked.
- Member-owned wellness data and private files are deleted.
- Assistant conversations are deleted immediately.
- Moderation reports involving the member are reduced to an anonymized record: report id,
  category, timestamps, and outcome, with no member identifiers, reported handle, profile
  snapshot, or free-text note.
- Audit events replace the member id with a random per-account pseudonym, keep event type
  and timestamps for 12 months, and drop free-text details; the pseudonym cannot be
  resolved back to the person.
- The email/account identity is released or anonymized as defined in technical discovery.

### 12. Assistant query

1. The entitlement layer confirms the account has `member_pro` or an active coach
   benefit; otherwise the member sees the upgrade state and no provider call happens.
2. Member asks a question.
3. Assistant uses the same authorization layer as the app and selects only an allowed
   backend tool.
4. The tool resolves the member identity and data scope; another member, a professional's
   data, and ungranted scopes are unreachable.
5. Assistant answers from the tool result and cites the data range and sources used.
6. A proposed write appears as a supervised action; nothing is written before
   confirmation. `Revisar` opens the owning screen prefilled, and the save there is the
   acceptance. The MVP allows only logging a meal, creating a routine, or adjusting a
   nutrition target.

## Edge Cases

- **Duplicate import:** same external id or matching fingerprint. Mark as duplicate, default to skip, allow explicit override with audit.
- **Missing external id:** use heuristics; require review when ambiguous; never silently deduplicate.
- **Unknown exercise:** preserve original name, create an alias candidate, and ask the member to map or create a canonical exercise.
- **Unknown food:** preserve the original label and quantity; require food selection/creation before deterministic nutrient calculation.
- **Unit mismatch:** convert to canonical metric units, preserve original value and unit, and show the conversion in provenance.
- **Imperial export:** accept imperial input, convert to metric for storage, preserve original units for audit.
- **Timezone ambiguity:** store UTC; use the member's profile timezone for display and daily aggregation; preserve source timezone when known.
- **Partial batch failure:** do not persist a partial batch; keep it in review with a per-record failure report.
- **Revert after manual edit:** keep the edited entity, mark the imported record `reverted_with_local_changes`, and report it.
- **Revert of a batch containing sessions used in statistics:** statistics recalculate after revert; no manual records are touched.
- **Food data changes after logging:** meal item snapshots remain immutable; new logs use current data.
- **Recipe serving changes:** changing servings recalculates per-serving values but does not rewrite previously logged meal snapshots.
- **Zero or negative quantities:** reject values that violate domain rules (for example negative weight, zero servings) with field-level errors.
- **Unsupported file type or oversized file:** reject before parsing with a clear error; never store executables or public files.
- **Prompt injection in an uploaded document:** treat document text as untrusted data; the AI must not follow instructions found in the document or call write tools from extracted text.
- **AI invents a value:** validation rejects fields without source evidence; estimated fields are flagged and require confirmation.
- **Professional invitation to an unregistered email:** hold the invitation pending registration until expiry.
- **Invitation accepted by a different email:** reject unless the account is verified and explicitly linked by the invited person.
- **Revocation during an active professional session:** the next request fails; the UI shows access revoked.
- **Multiple professionals:** each relationship has independent scopes; one professional cannot see another's grants or notes.
- **Professional assigned routine after revocation:** assignment is blocked; the member's existing snapshot remains and appears in Rutinas with provenance and a neutral "Relación finalizada" note. The assigned-routine card is hidden.
- **Member deletes account while a professional relationship is active:** revoke first, then delete member data and files; retain only the documented anonymized audit record.
- **Professional deletes account:** revoke their relationships; member data remains; audit records the revocation.
- **Cross-member IDOR attempt:** return not found or forbidden without leaking existence; log the attempt.
- **Assistant asks for data outside granted scope:** the tool denies the request; the assistant explains the limitation.
- **Export during import:** export reflects a consistent committed state, not a partially confirmed batch.
- **Clock skew / future dates:** accept but flag implausible timestamps for review; do not silently drop records.

## Social Layer (in MVP)

This section records the concepts for the confirmed social layer. It ships in the MVP;
if the schedule slips, friend requests and their in-app notifications are deferred
before the privacy matrix, blocking, or the streak.

| Concept | Purpose | Owner |
| --- | --- | --- |
| Public Profile | Opt-in handle, display name, bio, generated initials avatar, and visibility. | Member |
| Privacy Settings | Per-field visibility for profile, streak, and weekly summary. | Member |
| Friend Request | One member asks another to become mutual friends. | Requester |
| Friendship | Accepted mutual social link between two members. | Shared record; either member can remove |
| Block | One member hides both profiles and prevents contact. | Blocker |
| Moderation Report | Member-filed report about a profile or interaction, with a public-profile snapshot and an operator-controlled outcome. | Reporter; operator-managed |
| Streak | Derived count of consecutive completed weeks meeting the weekly session target locked at week start. | Member; computed projection |

Rules:

- Default visibility is private for every field.
- A friendship exists only after both members accept. There are no followers in the
  MVP.
- Blocking removes the friendship, hides both profiles from each other, and prevents
  new requests.
- Shareable fields are limited to handle, display name, generated initials avatar, bio,
  training streak, and this week's completed session count. Calories, macros, meals,
  weight, waist, body measurements, import data, professional relationships, and AI
  conversations are never shared.
- The shareable streak is weekly training consistency and the only streak in the MVP.
  There is no daily nutrition or logging streak.
- Weeks run Monday–Sunday in the member's profile timezone, and a session belongs to the
  week of its start time.
- A completed week below target resets the streak. The current week does not count until
  it is complete.
- A report keeps a snapshot of the reported public profile, is retained for 12 months, and
  is anonymized if either account is deleted. Only the operator changes its state.
- Each week uses the target in effect at its start; a later target change applies to
  future weeks only.
- Sharing is decided by the member's privacy setting. Plan tier never changes
  visibility: every viewer sees the same allowlist. No plan unlocks additional fields.
- A public profile is reachable by handle or link, is `noindex`, and has a preview that
  shows exactly what others see.
- Social data is included in export and account deletion.
- Public endpoints re-check visibility and block status on every request; caches
  must not outlive a visibility change.

## Commercial Layer

Pricing and payment processing are post-MVP. The MVP models plans and entitlements as
data, enforces them server-side, and seeds demo accounts so the gating is visible.

| Concept | Purpose | Owner |
| --- | --- | --- |
| Plan | Commercial tier: `member_free`, `member_pro`, or `pro_coach`. | Product |
| Subscription | An account's plan, status, period, and source. Billing provider fields are unused in the MVP. | Account holder |
| Entitlement | A feature or limit granted by a plan or a coach benefit. | Account |
| Coach Benefit | A linked member inherits pro member entitlements while the coach plan is active or in grace. | Shared relationship |
| Coach Plan Limit | Maximum active clients for a coach plan; 20 in the MVP. | Account |

Rules:

- A professional needs an active `pro_coach` subscription to accept invitations and to
  perform new assignments or proposals.
- A member linked to an active coach plan or its grace period inherits `member_pro`
  entitlements without a separate payment.
- The AI assistant is available only with `member_pro` or an active coach benefit.
- Imports are available on every plan. Free members get 3 batches or 5,000 rows per
  calendar month, whichever comes first; pro members have no monthly import cap. Imports
  are never cut off entirely.
- Comunidad, core logging, export, and account deletion are never gated by plan. Plan
  tier never changes which social fields are visible; every viewer sees the same
  allowlist. The member's privacy settings still decide whether anything is shared.
- Entitlements are checked server-side on every gated operation; they are never trusted
  from JWT claims or client state.
- A lapsed coach plan keeps client pro access for 14 days, then ends the coach benefit.
  Clients revert to `member_free`, keep their data, and keep their relationship and
  scopes.
- A lapsed coach cannot accept new invitations or create new assignments or proposals,
  but existing read grants remain until the member revokes them.
- Subscription status transitions: `active`, `grace`, `lapsed`, `cancelled`. Only
  `active` and `grace` grant benefits; no trial state is defined in the MVP.
- The MVP must not fake a checkout or present a seeded entitlement as real billing.
- Pricing, taxes, invoices, proration, and the payment provider are out of scope for the
  MVP; no price is displayed and no checkout exists.

## Data Rules

- IDs are UUIDs generated server-side.
- Timestamps are stored in UTC; display defaults to the member's timezone (Europe/Madrid initially).
- Canonical units are metric: kg, cm, km, minutes, kcal, grams. Original values and units are preserved in provenance. Display conversion to kg or lb is presentation-only; stored values remain metric.
- Nutrient calculations use structured food data and explicit quantities. Estimates are marked as estimates. A quick entry is always labeled and is never presented as a food or recipe.
- Meal items, imported records, and audit events preserve snapshots; later library changes do not rewrite history.
- A member has at most eight meal labels; renaming regroups history by label, and removing a label requires moving or deleting its items. A quick entry cannot be used as a recipe ingredient.
- Authorization is enforced in the backend for every read and write. Client-side checks are usability only.
- Audit events are append-only, except for the account-deletion pseudonymization, and member-visible where they concern the member's data.
- Private files are never served publicly; access is time-limited and authorized.
