# Context

Shared vocabulary for FitOS. This is a glossary, not a product brief, decision log, or implementation plan.

The product UI is Spanish-first and i18n-ready. Project documents are written in English. Spanish UI labels appear in parentheses only where the distinction matters.

## Glossary

### Account

The authentication identity used to sign in. An account is created with email/password or Google OAuth. One account maps to exactly one member or one professional profile in the MVP.

### Primary Destination

One of the four member tabs (Hoy, Entreno, Nutrición, Progreso) or one of the professional tabs (Clientes, Plantillas, Invitaciones, Perfil). A primary destination occupies the bottom bar on mobile and the sidebar or icon rail on larger screens; it is reserved for work the member or professional returns to routinely.

### Global Surface

A full-screen route outside the tab bar: Importar, Asistente, Comunidad, Ajustes, and Notificaciones. A global surface has one canonical entry per viewport and never consumes a primary destination slot.

### Member

The person who owns their wellness data and uses FitOS autonomously. A member may invite professionals, but remains the owner of training, nutrition, progress, and profile data. UI: *usuario*.

### Professional

A trainer or nutritionist invited by a member. A professional has their own account and professional profile, can be linked to multiple members, and only sees data covered by an active access scope. UI: *profesional*.

### Trainer

A professional whose specialty is training. A trainer may assign routines within a granted training scope.

### Nutritionist

A professional whose specialty is nutrition. A nutritionist may propose daily nutrition targets within a granted nutrition scope. Full meal-plan assignment is a later evolution, not part of the MVP.

### Social Viewer

A signed-in or anonymous person who views a member's opted-in public profile. Every social viewer sees the same allowlisted fields, subject to the member's visibility settings and any block. Plan tier never changes what a viewer sees.

### Professional Relationship

The invitation-based link between one member and one professional. It has a status (`invited`, `active`, `declined`, `revoked`, `expired`) and owns the access grants for that pair. A member may have multiple professional relationships; a professional may have many members.

### Access Scope

A named data domain that can be granted to a professional. MVP scopes: `training`, `nutrition`, `progress`. Scopes are granted explicitly by the member and checked on every backend operation.

### Grant

The member's authorization for one access scope inside a professional relationship. A grant records when it was created and when it was revoked. Grants are additive; the absence of a grant means no access.

### Revocation

The member's act of ending a grant or an entire professional relationship. Revocation takes effect immediately on the next backend request, independently of token expiry.

### Weekly Session Target

The member's effective-dated weekly session goal, default 3, edited in the Entreno week summary. It is the shared input for weekly consistency and the training streak. It is read-only in Hoy and Progreso, and it is locked at each week's start.

### Streak

A derived count of consecutive completed weeks in which the member met the weekly session target that was locked at the start of each week. Weeks run Monday–Sunday in the member's timezone, and a session counts from its start time. A completed week below target resets the streak to zero. Deleting or reverting a session recomputes it immediately. It is computed from sessions and targets, never stored as the source of truth. The training streak is the only streak in the MVP and the only shareable one.

### Public Profile

The opt-in social identity of a member: handle, display name, generated initials avatar, optional bio, and only the allowlisted training streak and this week's completed session count. Private by default. UI: *perfil público*.

### Friendship

A mutual social link created only after both members accept a request. There are no followers. Either member can remove it.

### Friend Request

A pending request from one member to another to become friends. It can be accepted, declined, or cancelled, and it expires.

### Block

A one-way action that removes any friendship, hides both profiles from each other, and prevents new requests. The other member is not told.

### Moderation Report

A member's report about a public profile or friend interaction, stored as an auditable moderation item. It records the reporter, the reported member, a reason, an optional note, a timestamp, the reported handle, and a snapshot of the public profile fields visible at report time. States are `open`, `actioned`, and `dismissed`; only the operator changes them, and the reporter is not told the outcome. Reports are retained for 12 months and then purged. When an account is deleted, the report is reduced to an anonymized record with no member identifiers or free-text note.

### Visibility

The per-field social setting: `private` (only the member), `friends` (accepted friends), or `public` (anyone with the link). Private is the default for every field.

### Community

The social surface where a member manages friends, requests, their public profile preview, and privacy. It is a global surface, not a primary tab in the MVP. UI: *Comunidad*.

### Exercise

A canonical movement or activity in the exercise library, with a stable identity, name, type (strength or cardio), and optional muscle group/equipment metadata. Canonical exercises are shared; members may also create custom exercises.

### Exercise Alias

A source-specific name mapped to a canonical exercise. Aliases preserve the original label and provider (for example `Bench Press` from Hevy → canonical `Barbell Bench Press`) so imported data keeps its provenance.

### Routine

A planned sequence of exercises and target sets that a member can start. A routine is a plan, not a performed session. UI: *rutina*.

### Routine Assignment

A trainer's action of assigning a routine to a member. In the MVP, the assignment creates a member-owned snapshot of the routine with provenance to the trainer. Revoking access stops future assignments or updates but does not delete the member's copy or historical sessions.

### Session

A performed training occurrence with a start time, optional end time, exercises, sets, and a source (`manual` or an import provider). A session is evidence of what happened, not a plan. UI: *sesión*.

### Session Exercise

One exercise performed inside a session. It references a canonical exercise and contains one or more sets, or cardio metrics such as duration, distance, and average heart rate.

### Set

One performed group of repetitions within a session exercise, with repetitions and weight in canonical units. Cardio activities may omit sets.

### Food

A canonical food item with a name, optional brand/barcode, serving basis, and nutrient values. Foods come from Open Food Facts or are created by a member.

### Food Nutrient

One nutrient amount for a food, expressed per basis quantity with a unit (for example protein grams per 100 g). The model is extensible beyond calories, protein, carbohydrates, and fat.

### Recipe

A reusable preparation made of ingredients and instructions, with nutrients calculated from its ingredients. A recipe is not a consumed meal. UI: *receta*.

### Recipe Ingredient

A food plus a quantity and unit inside a recipe. Ingredient changes recalculate the recipe's nutrients.

### Meal Label

A member-defined meal section name and order, defaulting to Desayuno, Comida, Cena, and Snacks. Labels are shared across dates; renaming regroups existing entries. UI: *comida* or *sección de comida*.

### Meal

A consumption event at a point in time, grouped under a meal label. A meal contains meal items and belongs to a member.

### Meal Item

A snapshot of a food, recipe, or quick entry and the quantity consumed, including the calories and macronutrients used at logging time. The snapshot prevents later food-data updates from rewriting history.

### Quick Entry

A logged item with inline calories and macros and no food or recipe reference. It is always labeled as an entry without food provenance and cannot be used as a recipe ingredient. UI: *entrada rápida*.

### Nutrition Target

A member's daily energy and macronutrient goal. A target may be self-set or proposed by a nutritionist; the member owns the active target and may override it. UI: *objetivo nutricional*.

### Import Batch

A single confirmed import operation containing imported records from one source file. A batch is atomic and can be reverted. UI: *lote de importación*.

### Import Allowance

The plan-based limit on imports. Free members may import 3 batches or 5,000 accepted
rows per calendar month in their profile timezone, whichever comes first; a batch counts
when confirmed. Pro members have no monthly import cap in the MVP. The allowance never
blocks reading or exporting existing data.

### Imported Record

One record extracted from an import batch, including the original payload, external identifier (if any), normalization result, confidence, validation status, and references to the persisted entity.

### Intermediate Import Record

The provider-agnostic contract that every parser must emit before normalization. Parsers never write directly to business tables. MVP record types: `workout_session`, `meal_entry`, `body_measurement`.

### Source Provider

The origin of imported data, for example `hevy`, `strong`, `myfitnesspal`, `generic_csv`, `generic_json`, or `manual`.

### Provenance

The preserved origin of a datum: provider, original name, original values, original units, timezone when known, import batch, applied canonical mapping, and extraction confidence.

### AI Recipe Extraction

The supervised use of a multimodal model to read a recipe from a PDF or image and propose ingredients, quantities, and instructions. Extraction produces a proposal with per-field confidence; it never persists data without member confirmation.

### AI Assistant

A contextual assistant that answers questions using real member data through authorized backend tools. It may propose actions but cannot execute a write without explicit confirmation.

### Supervised Action

An AI-generated proposal that requires member review and confirmation before it changes data. Every supervised action records what was proposed, what was accepted, and what was discarded.

### Deterministic Calculation

A nutrient or training calculation performed by code from structured inputs, with no model inference. Deterministic calculations take precedence over AI estimates whenever structured data exists.

### Estimated Value

A value inferred from an image, free text, or incomplete source. Estimated values must be visibly marked and must never be presented as exact measurements.

### Export

A member-initiated download of their data in CSV and/or JSON, including provenance where applicable. Export must remain available regardless of subscription state.

### Plan

A commercial tier assigned to an account: `member_free`, `member_pro`, or `pro_coach`. Do not use "plan" for a routine or a nutrition target. UI: *plan*.

### Entitlement

A feature or limit granted by a plan or by the coach benefit, resolved server-side on every gated operation. Entitlements never affect data ownership or export.

### Coach Benefit

The `member_pro` entitlement a member inherits while linked to a professional with an active coach plan. It survives a 14-day grace period after the coach plan lapses, then ends while the member keeps their data and scopes.

### Audit Event

An append-only record of security-relevant or data-changing activity, such as professional access, grant changes, imports, reverts, exports, and account deletion.

## Rejected / Ambiguous Terms

### User

Use `Account` for the authentication identity and `Member` for the data owner. Reason: "user" hides the ownership boundary that matters for professional collaboration.

### Client

Use `Member`. Reason: "client" implies the professional owns or manages the person; FitOS keeps the member as the data owner.

### Coach

Use `Professional` or the specific `Trainer` / `Nutritionist`. Reason: "coach" conflates specialties and commercial roles.

### Training Plan

Use `Routine` for a training plan and `Nutrition Target` for a nutrition goal. Reserve `Plan` for the commercial tier. Reason: "plan" is overloaded and hides whether the artifact is performed, assigned, proposed, or purchased.

### Workout

Use `Routine` for a planned sequence and `Session` for a performed occurrence. Reason: the same word for plan and performance breaks history and import semantics.

### Sync

Use `Import` for file-based ingestion in the MVP. Reserve `Sync` for future automatic provider integrations. Reason: they have different failure, consent, and idempotency models.

### Permission

Use `Access Scope` for the data domain and `Grant` for the member's authorization. Reason: a generic permission matrix obscures revocation and ownership.

### Follower

Not an MVP concept. Use `Friendship` and `Friend Request`. Reason: followers are one-way and make visibility, blocking, and consent harder to explain.

### Feed

Use `Community` for friend and profile management. Reserve `Feed` for a future activity stream, which the MVP does not include. Reason: a feed implies public or semi-public activity that conflicts with the allowlist and private-by-default rules.

### Admin

Not an MVP role. If an operational role is needed later, name it explicitly and define its powers. Reason: "admin" is a placeholder that invites unbounded access.

### Data

Name the entity: session, meal, recipe, food, grant, audit event, etc. Reason: "data" hides retention, ownership, and access rules.
