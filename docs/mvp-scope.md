# MVP Scope

## MVP Thesis

A member can bring fragmented training and nutrition history into one member-owned place, understand it, import it with provenance, supervise AI assistance, and optionally collaborate with a professional who never takes ownership of the data.

The MVP must prove the full loop, not just one module:

```text
own data → import data → understand data → share data → revoke access
```

The full dossier MVP is the target. The sequencing below protects the core loop first and adds the highest-risk capabilities once the foundations are stable.

## Included

### Epic 0 — Foundations and identity

- Separate repositories for `fitos-backend`, `fitos-web`, `fitos-docs`, and `fitos-infra`.
  The infrastructure repository owns the integrated local environment.
- Docker Compose with PostgreSQL, MinIO, Mailpit, FastAPI, Next.js, and Caddy.
- Migrations, seed data, healthchecks, and `.env.example`.
- Account registration, email/password login, Google OAuth, email verification, password reset, logout, session rotation.
- Member profile: display name, timezone, locale, units (kg/lb display, metric
  storage).
- Role-aware routing for member and professional surfaces.
- Light and dark themes with semantic design tokens and base components from `DESIGN.md`; light is the default and the member selects the theme explicitly in Ajustes. There are two values, `light|dark`, and no automatic or system mode; the last choice is also kept in a cookie so no page flashes the wrong theme.
- Test harness: pytest, Vitest, Playwright, lint/type checks.

**Acceptance:** a new member can register, verify, sign in, complete a profile, and reach an empty dashboard from a clean `docker compose up`.

### Epic 1 — Training loop

- Seed exercise library plus custom exercises.
- Exercise aliases.
- Routine creation, editing, archiving, and reuse.
- Manual strength sessions with exercises, sets, reps, and weight.
- Manual cardio sessions with duration, distance, and optional heart rate.
- Session history and detail.
- Progress views: weekly volume, session frequency, exercise progression.
- Minimal body measurements (weight, optional waist) and a trend view.
- One optional weight goal per member, with no history; the server computes the remaining kilograms, the progress, and whether it is reached.

**Acceptance:** create a routine, log a session, see it in history, log a body weight entry, and verify the progress views reflect only completed, non-deleted sessions and measurements.

### Epic 2 — Nutrition loop

- Open Food Facts search plus manual foods.
- Food nutrients with basis quantities and units.
- Recipe creation with ingredients and quantities.
- Deterministic calorie and macro calculation.
- Meal logging with food or recipe items and macro snapshots.
- Daily and weekly intake views.
- Self-set nutrition targets.
- Nutritionist-proposed targets (accept, override, reject).

**Acceptance:** log a meal and a recipe, verify deterministic macros and snapshots, and confirm that a later food change does not rewrite historical logs.

### Epic 3 — Import engine

- Import batch upload with size/type validation.
- Provider detection and parser versioning.
- Intermediate import record contract.
- Normalization and exercise/food mapping.
- Duplicate detection and review.
- Preview and explicit confirmation.
- Atomic persistence and provenance.
- Batch revert, including the manual-edit edge case.
- Generic CSV/JSON mapping flow.
- Hevy, Strong, and MyFitnessPal-style adapters.

**Acceptance:** import a Hevy fixture, a Strong fixture, and a MyFitnessPal fixture, review mappings, confirm, inspect provenance, revert each batch, and verify manual records survive.

### Epic 4 — AI supervision

- Provider-agnostic AI adapter with DevExpert Inference as the default.
- AI features are a pro entitlement; free members see a feature explanation and a link to
  Ajustes > Plan.
- Server-only boundary, safe degradation, no automatic retries, and untrusted-output
  validation per `docs/ai/`.
- Recipe extraction from PDF/image with per-field confidence.
- Review UI for low-confidence and estimated fields.
- Deterministic nutrient calculation after confirmation.
- Contextual assistant with authorized backend tools.
- Supervised actions: the assistant may propose logging a meal, creating a routine, or
  adjusting a nutrition target; all require confirmation.
- Assistant conversation history is retained for 90 days after the last message and can
  be deleted by the member.
- AI usage and cost logging.

**Acceptance:** extract a recipe, correct a low-confidence field, confirm, verify deterministic macros, ask a question against real history, and confirm no write happens without approval.

### Epic 5 — Professional collaboration

- Member invitation by email with scopes.
- Professional accept/decline; invitation expiry.
- Granular grants: `training`, `nutrition`, `progress`.
- Professional client list and scope-limited client detail.
- Trainer routine assignment as a member-owned snapshot.
- Nutritionist target proposal. Full meal-plan assignment is a later evolution, not part of this MVP.
- Member override/archive.
- Grant and relationship revocation with immediate effect.
- Member-visible audit trail.

**Acceptance:** invite a trainer, grant `training`, receive an assigned routine, revoke, verify access is gone on the next request, and verify the member's routine copy remains.

### Epic 6 — Social and sharing (in MVP)

- Opt-in public profile with handle, display name, bio, generated initials avatar, and
  preview.
- Privacy matrix: profile, streak, and weekly summary visibility (private, friends,
  public).
- Mutual friend requests by handle or invite link; accept, decline, remove.
- Shareable training streak and this week's session count; nutrition and body data stay
  private.
- Block and report, with operator email, manual out-of-band triage, and report states
  `open`, `actioned`, and `dismissed`.
- Public profile route with `noindex`, no health data, and no email discovery.
- Every viewer sees the same allowlist: training streak and this week's session count.
  The member's privacy settings still control whether anything is shared at all.
- Notifications are in-app; only professional invitations and security events send email.
- Social data included in export and account deletion; moderation reports are anonymized
  on deletion and retained for 12 months.
- The public-profile feature is config-flagged off until blocking, reporting, the privacy
  matrix, the preview, `noindex`, deletion and export coverage, and rate limiting all
  work. Even then, each member opts in and starts private.

**Acceptance:** set the profile to private, verify it is not visible to a friend;
change it to friends, verify only accepted friends see the opted-in fields; send,
accept, and remove a friend request; block a member and verify both profiles
disappear from each other; file a report and verify the operator email and audit record;
export and delete a social account and verify profiles, friendships, and blocks are
removed and reports are anonymized.

### Epic 7 — Portability and hardening

- CSV/JSON export with provenance, including the member's own social graph and assistant
  conversations.
- Account deletion with relationship revocation, file cleanup, and report anonymization.
- Audit coverage for security-relevant actions.
- Authorization matrix tests, including IDOR and assistant bypass.
- Responsive validation at 390×844, 768×1024, and 1280×800+.
- Accessibility pass on primary flows.
- Seed demo data and a reproducible demo script.
- README, architecture notes, and known limitations.

**Acceptance:** export a complete member archive, delete a demo account, verify private files are gone, and pass the security and responsive checks.

### Epic 8 — Plans and entitlements (seeded)

- Plan model: `member_free`, `member_pro`, `pro_coach`.
- Subscription status transitions: `active`, `grace`, `lapsed`, `cancelled`; no trial
  state is defined in the MVP.
- Server-side entitlement checks on every gated operation; never trusted from the
  client.
- AI assistant and AI recipe extraction are pro; free members see an upgrade
  explanation.
- Imports are available on every plan with a free allowance of 3 batches or 5,000 rows
  per calendar month, whichever comes first.
- Comunidad, core logging, export, and account deletion are never gated; every viewer
  sees the same social allowlist.
- Professional coach requires an active coach plan to accept invitations and to create
  assignments or proposals; the active-client cap is 20 for the MVP.
- Linked members inherit pro member entitlements while the coach plan is active or in its
  grace period.
- A 14-day grace period after the coach plan lapses, then the benefit ends while data,
  relationships, and scopes are kept.
- Plan status and entitlement summary in Ajustes (member) and Perfil (professional).
- Seeded demo plans labeled "Plan de demostración — sin cobro", with names and
  entitlements only; no prices, checkout, payment provider, webhook, invoice, or tax
  handling.

**Acceptance:** a free member sees the assistant explanation, can still import within
the free allowance with a cap message that names the reset date, and can use Comunidad; a pro member gets the assistant and uncapped
imports; a coach accepts an invitation, assigns a routine, and a
linked member inherits pro; after simulated lapse the client keeps pro through grace
and then reverts to free with all data intact.

## Excluded

- Native iOS/Android apps.
- HealthKit, Health Connect, wearable sync, and direct provider APIs.
- Automatic bidirectional synchronization.
- Marketplace, professional discovery, real payment processing, checkout, invoices,
  tax handling, or financial reporting. Plans and entitlements are seeded for the
  demo only.
- Chat, video, or real-time messaging.
- Automatic meal planning, diet generation, or menu optimization.
- Clinical diagnosis or medical recommendations.
- Universal sport coverage.
- Public API, admin backoffice, public activity feed, leaderboards, or challenges.
- Direct messaging, comments, or a social graph beyond mutual friends.
- Sharing nutrition, weight, meals, body measurements, or professional data
  publicly.
- Goal-date projections, predictions, or expected-progress bands for the weight goal.
- Public production deployment, SLAs, or multi-region operations.
- Product-market validation as a build gate.

## First Vertical Slice

**First vertical slice: the training loop** — account → profile → exercise library →
routine → manual session → history → progress.

Why this slice first:

- It exercises identity, authorization, the core domain, persistence, and the responsive UI end to end.
- It produces visible value without waiting for imports or AI.
- It creates the data that later import, assistant, and professional flows depend on.
- It validates the FastAPI + Next.js + PostgreSQL + Docker Compose foundation before adding parsers and models.

Out of scope for the first training slice: imports, AI, and professional features. A
thin seeded plans skeleton ships with or before this slice because later gated features
depend on it; the full plan UI can follow.

## Delivery Sequence

| Order | Slice | Depends on | Main risk |
| --- | --- | --- | --- |
| 0 | Foundations and identity (Epic 0) | — | Auth, Docker Compose, migrations, session security |
| 1 | Plans and entitlements, seeded (Epic 8) | Epic 0 | Server-side gating, grace periods, seeded-only billing |
| 2 | Training loop (Epic 1) | Epic 0 | Domain modeling of planned vs performed |
| 3 | Nutrition loop (Epic 2) | Epic 0 | Deterministic macros and snapshots |
| 4 | Import engine (Epic 3) | Epic 1, Epic 2, Epic 8 | Heterogeneous formats, duplicates, revert semantics |
| 5 | AI supervision (Epic 4) | Epic 2, Epic 3, Epic 8 | Hallucination, prompt injection, cost |
| 6 | Professional collaboration (Epic 5) | Epic 8, Epic 1, Epic 2 | Authorization, revocation, ownership |
| 7 | Social and sharing (Epic 6) | Epic 1, Epic 2, Epic 8 | Privacy matrix, public exposure, moderation, scope |
| 8 | Portability and hardening (Epic 7) | all | Security, export completeness, responsive quality |

Delivery order differs from epic numbering: the thin plans layer is built early because
gated features depend on it, while the full entitlements polish ships with its own epic.

Rules:

- Do not start Epic 3 before Epics 1 and 2 have stable persistence contracts.
- Do not start Epic 4 or Epic 5 before Epic 8 enforces entitlement checks on the server.
- Do not start Epic 5 before training and nutrition records exist to share.
- Do not start Epic 6 before the privacy matrix, blocking, and export/deletion
  coverage are designed. A public profile without those is not shippable.
- Do not let AI features write directly to business tables.
- Do not mark an epic complete without its acceptance tests and evidence.

## Validation Plan

### Per-epic gates

- Unit and integration tests for the epic's domain rules.
- API contract updated and frontend types regenerated.
- Authorization tests for member and professional access.
- Browser check at mobile and desktop for any UI introduced.
- Audit events verified for security-relevant actions.

### Cross-cutting gates

- `docker compose up --build` from a clean checkout.
- Full acceptance journey run in the demo environment.
- No uncaught console errors or failed network requests in tested flows.
- Responsive matrix: 390×844, 768×1024, 1280×800+.
- Keyboard navigation and visible focus on primary flows.
- Export/revert/revocation verified with negative tests.
- No secrets in git; private files inaccessible without authorization.

### Test data

- Synthetic Hevy, Strong, MyFitnessPal, and generic fixtures with documented assumptions.
- Golden nutrition cases with known ingredients and expected macros.
- Seed demo member, professional, routines, sessions, foods, recipes, and meals.
- Seed one `member_free`, one `member_pro`, and one `pro_coach` account so every gated
  state is reproducible, plus a linked member who inherits pro through the coach.
- Negative fixtures: malformed CSV, missing ids, unknown exercises, unit variants, oversized file, duplicate batch.

## Definition of Success

The MVP is successful when:

1. The full loop works: own, import, understand, share, revoke.
2. A member can use training and nutrition independently.
3. Imports preserve provenance and can be reverted safely.
4. Nutrition calculations are deterministic and estimates are transparent.
5. AI assists without inventing data or bypassing confirmation.
6. Professional access is granular, auditable, and immediately revocable.
7. Data is exportable and private files are not public.
8. Social sharing is opt-in, private by default, and limited to non-sensitive fields.
9. Plan gating is server-side, reproducible from seeded accounts, and never blocks
   recorded data, export, or deletion.
10. The app is coherent at mobile, tablet, and desktop sizes in light and dark themes.
11. The stack starts from one documented command and the demo is reproducible.
12. The repository documents what works, what does not, and what remains open.

## Scope Guardrails

The full MVP plus self-hosted operations is ambitious for a solo, 8–12 week part-time build. If the schedule slips, descope in this order:

1. Dark theme (keep light complete and token-driven so dark can be added without rework).
2. Generic CSV/JSON import → keep Hevy/Strong adapters.
3. Professional routine/target assignment → keep read-only scopes, audit, and revocation.
4. Contextual assistant → keep supervised recipe extraction.
5. Recipe extraction → keep manual recipes and deterministic nutrition.
6. Friend requests/notifications → keep the public profile, privacy controls, and the training streak, and ship friends in the next phase.

Do not descope the privacy matrix, blocking, export/deletion coverage, or the
training streak while keeping any public profile.

Never descope:

- Member ownership and export.
- Authorization and revocation.
- Import provenance and revert.
- Deterministic nutrition or estimate transparency.
- Private files and audit for security-relevant actions.

## Scope Decisions

- Streak formula: resolved. Training only, completed weeks only, Monday–Sunday in the
  member's timezone, session start time, strict reset on a missed week, immediate
  recompute after deletion or revert, and the target locked at week start.
- Handle policy: resolved. Lowercase, 3–30 characters, letters, numbers, underscore, and
  hyphen only; must start with a letter; reserved names blocked; changeable at most once
  per 30 days; old links resolve to a safe not-found.
- Moderation and report handling: resolved. Reports are emailed to the operator and
  triaged out-of-band; the public profile is config-flagged off until the full
  trust-and-safety gate is in place.
- Coach active-client cap: resolved at 20 active clients for the MVP, with a Finalizados
  filter. It is a product limit, not a pricing decision.
- Grace banner audience: resolved. The professional sees it in Perfil and a compact
  version in Clientes; the member sees "Pro por tu coach" in Ajustes > Plan without a
  countdown.
- Free assistant state: resolved. A calm explanation of the feature and pro, with a link
  to Ajustes > Plan; no waitlist or request form.
- Weight goal: resolved in `nature-overhaul` (v0.10.0). One optional goal per member,
  set, edited or removed from Progreso > Cuerpo, with no history. The server stores the
  starting weight and computes the remaining kilograms, the progress, and whether the goal
  is reached (`progress-api`). No goal-date projections, predictions, or expected-progress
  bands.
- Visual overhaul: resolved in `nature-overhaul` (v0.10.0). `DESIGN.md` v3.0 (wood and warm
  charcoal palette, Fraunces + Figtree, own SVG charts, shared `app/ui/` components) is
  applied to every screen, with error pages in the app and in Caddy. Out of this scope:
  emails stay plain text, no PWA manifest, no professional views, no streaming or
  suggestions in the assistant, no range selector on Progreso charts (08c), no
  celebrations, and no «Siguiente sesión» card on Hoy.
