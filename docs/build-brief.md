# Build Brief

## Problem

A person's fitness and nutrition history is usually split across several apps and services. Training lives in Hevy, Strong, or a coach platform; nutrition lives in MyFitnessPal, Cronometer, or Yazio; activity may live in a wearable. The consequences are practical:

- there is no single view of long-term progress;
- changing apps means losing or manually rebuilding history;
- the same exercise or food has different names, units, and meanings across sources;
- sharing relevant information with a trainer or nutritionist means screenshots, exports, or duplicated entries;
- exports rarely import cleanly anywhere else.

The opportunity is not another workout logger or a cheaper coaching platform. It is a member-owned layer that unifies heterogeneous training and nutrition data, preserves provenance, makes uncertainty visible, and optionally lets a professional collaborate without taking ownership of the member's data.

## Current Workaround / Existing System

- Multiple consumer apps, each optimized for one domain.
- CSV exports used as archives, not as portable history.
- Spreadsheets and screenshots to compare sources or share with a professional.
- Manual re-entry when switching tools.
- Coaching platforms such as Trainerize, Everfit, TrueCoach, Harbiz, PraxiaFit, and Trainera optimize for the professional's workflow; the member's data is often locked into the professional's account.

The research signals demand for continuity and interoperability, but does not prove willingness to pay or market size. That remains product research, not an MVP acceptance criterion.

## Target Users

### Primary: autonomous member

A general-public person in Spain who tracks training, nutrition, or both. They may already use one or more apps and may want to migrate history. They want to understand their progress, keep their data, and decide whether to share it. Spanish-first UI; mobile use is expected, with tablet and desktop support.

### Secondary: invited professional

A trainer or nutritionist invited by a member. They need to accept an invitation, see only the scopes the member granted, review progress, assign routines (trainer) or propose nutrition targets (nutritionist), and lose access immediately when the member revokes it.

### Explicitly not the primary user

Clinical patients, high-performance teams, marketplace professionals, and platform administrators. Their needs are out of MVP scope.

## Goals

1. Give the member one coherent, long-term history of training and nutrition.
2. Make file-based import a first-class capability: detect, normalize, preview, confirm, persist, audit, and revert.
3. Preserve provenance and original meaning for every imported record.
4. Calculate nutrition deterministically from structured food and recipe data, and mark estimates as estimates.
5. Use AI for supervised recipe extraction and contextual answers, never for silent
   writes or invented values.
6. Enable optional professional collaboration with explicit, granular, revocable grants.
7. Keep member data portable through CSV/JSON export.
8. Deliver a responsive webapp that works at mobile, tablet, and desktop sizes.
9. Build the backend in FastAPI and the frontend in Next.js as a deliberate learning experience outside Spring Boot.
10. Run the whole stack locally with Docker Compose for reproducible demos and evaluation.

## Non-Goals

- Native iOS/Android apps.
- HealthKit, Health Connect, or direct wearable synchronization.
- Automatic bidirectional sync with third-party providers.
- Marketplace, professional discovery, real payment processing, checkout, invoices,
  or tax handling. Plans and entitlements are modeled and seeded; real billing is
  post-MVP.
- Chat, video calls, or real-time messaging between members and professionals.
- Automatic meal planning, diet generation, or menu optimization.
- Clinical diagnosis, treatment, or medical recommendations.
- Universal coverage of every sport or activity type.
- Public API, admin backoffice, public activity feed, leaderboards, challenges, comments, or direct messaging.
- Sharing nutrition, body measurements, meals, or professional data publicly.
- Public production hardening, SLAs, or multi-region deployment.
- Product-market validation (interviews, pricing tests, landing-page experiments) as part of the build acceptance.

## MVP Slice

The target is the full dossier MVP, not a narrower import-only slice. It includes the following capabilities.

### Identity and profile

- Account creation with email/password and Google OAuth.
- Email verification and password reset in the local environment.
- Member profile: display name, units (kg/lb display, metric storage), timezone,
  locale (`es-ES`, read-only in the MVP).
- Account settings, data export, and account deletion.
- Role-aware entry points for members and professionals.

### Training

- Seed exercise library plus member-created exercises.
- Exercise aliases for imported names.
- Create, edit, archive, and reuse routines.
- Log strength sessions with exercises, sets, reps, and weight.
- Log cardio sessions with duration, distance, and optional heart rate.
- History list and session detail.
- Basic progress views: weekly volume, session frequency, exercise progression.
- Minimal body measurements (weight, optional waist), a trend view, and one optional weight goal.
- Trainer-assigned routines as member-owned snapshots with provenance.

### Nutrition

- Food search through Open Food Facts and manual food creation.
- Recipe creation with ingredients and quantities.
- Deterministic calorie and macronutrient calculation.
- Meal logging with food or recipe items.
- Macro snapshots at logging time.
- Daily and weekly intake views.
- Self-set and nutritionist-proposed nutrition targets. Full meal-plan assignment is a later evolution, not part of the MVP.

### Imports

- Generic CSV and JSON import with a mapping/preview step.
- Hevy workout import adapter.
- Strong workout import adapter.
- MyFitnessPal-style nutrition import adapter backed by a frozen synthetic fixture;
  generic CSV covers unsupported formats.
- Intermediate import model, normalization, duplicate detection, preview, explicit confirmation, provenance, and batch revert.
- Import batches and imported-record audit trail.

### AI

- Recipe extraction from PDF or image with per-field confidence and uncertainty flags.
- Member review and confirmation before persistence.
- Deterministic nutrient calculation after confirmation.
- Contextual assistant that queries real member data through authorized backend tools.
- Assistant proposals are supervised actions; no unilateral writes. In the MVP it may
  propose only logging a meal, creating a routine, or adjusting a nutrition target.
- Assistant conversations are retained for 90 days after the last message and can be
  deleted by the member.
- Provider-agnostic AI adapter with DevExpert Inference as the default; model ids are
  environment-configurable.
- AI features are a pro entitlement; free members see a feature explanation and a link to
  Ajustes > Plan rather than a broken assistant. There is no waitlist or request form.
- Server-only provider boundary, safe degradation, and a no-automatic-retry policy; see
  `docs/ai/provider-boundary.md`.

### Professional collaboration

- Member invites a trainer or nutritionist by email.
- Professional accepts, declines, or lets the invitation expire.
- Granular scopes: `training`, `nutrition`, `progress`.
- Read access only within granted scopes.
- Trainer can assign routines; nutritionist can propose nutrition targets, both within granted scopes.
- Member can override or archive assigned artefacts.
- Immediate revocation of a grant or the whole relationship.
- Member-visible audit trail of professional access and changes.

### Plans and entitlements (seeded)

- Three plans: `member_free`, `member_pro`, and `pro_coach`.
- AI assistant and AI recipe extraction require pro member access or an active coach
  benefit. This is the defining pro feature.
- Imports are available on every plan. The free allowance is 3 batches or 5,000 rows
  per calendar month, whichever comes first; pro has no monthly import cap.
- Comunidad, core logging, export, and account deletion are never gated. Every viewer
  sees the same social allowlist; plan tier never changes visibility.
- Notifications are in-app; only professional invitations and security events also send
  email.
- A professional coach needs an active coach plan to accept invitations and to create
  assignments or proposals.
- A member linked to an active coach plan or its grace period inherits pro member
  entitlements.
- The coach plan is a single seeded plan with an active-client cap of 20; it is not a
  pricing statement.
- A lapsed coach plan keeps client pro access for 14 days, then ends the coach benefit
  while keeping data, relationships, and scopes.
- Plan state is seeded for the demo; no card collection, payment provider, webhook, or
  invoice in the MVP. Plan status is visible in Ajustes and Perfil.

### Social and sharing (in MVP)

- Opt-in public profile with handle, display name, bio, generated initials avatar, and preview.
- Privacy matrix: profile, streak, and weekly summary visibility (private, friends, public).
- Mutual friend requests by handle or invite link; accept, decline, remove.
- Shareable training streak and this week's session count; nutrition and body data stay
  private.
- Block and report, with an operator email, manual out-of-band triage, and audit.
- No public feed, leaderboard, challenge, or direct messaging in the MVP.
- Social data included in export and account deletion.

Social sharing is part of the MVP. To protect the 8–12 week schedule, the descope
order drops dark mode and generic import before it drops the privacy matrix or
blocking; see `docs/mvp-scope.md`.

### Portability and privacy

- CSV/JSON export of member data, including provenance, the member's own social graph,
  reports they filed, and assistant conversations.
- Private file storage with time-limited access.
- Backend authorization on every resource and operation.
- Audit events for access, imports, reverts, exports, grants, visibility changes, blocks, and deletion.
- No public files, no cross-member data leakage, no assistant bypass of authorization.
- Account deletion removes profile, social graph, blocks, and assistant conversations, not
  just wellness records, and anonymizes moderation reports.

### Platform and operations

- FastAPI backend, Next.js frontend, PostgreSQL, MinIO, and a reverse proxy via Docker Compose.
- Local Mailpit for verification/reset emails.
- Migrations, seed data, healthchecks, and a one-command demo startup.
- Automated tests and a manual browser validation matrix.

## Validation Plan

### Automated verification

- Unit tests for parsers, normalization, unit conversion, nutrition calculations, target calculations, and permission checks.
- Integration tests against a disposable PostgreSQL database for imports, batch revert, meal snapshots, grants, revocation, and assistant tools.
- End-to-end tests for the primary member journeys and the professional invitation flow.
- Parser fixtures are synthetic; each fixture documents its source assumptions and
  expected mapping.

### Manual verification

- Browser checks at 390×844 (mobile), 768×1024 (tablet), and 1280×800 or wider (desktop).
- Every primary screen checked in light and dark themes.
- No uncaught console errors and no failed network requests in the tested journeys.
- Keyboard navigation and visible focus on the primary flows.
- Spanish UI copy review and i18n key coverage.

### Acceptance journeys

1. Create an account, complete a profile, and sign in again.
2. Create a routine, log a session manually, and see it in history and progress.
3. Search a food, log a meal, and see deterministic macros with a snapshot.
4. Create a recipe manually and log it as consumed.
5. Import a Hevy-format file, review mappings, confirm, inspect provenance, and revert the batch without deleting manual records.
6. Import a Strong-format file and a generic CSV/JSON file with the same review-and-revert guarantees.
7. Extract a recipe from a PDF/image, review low-confidence fields, confirm, and calculate nutrients deterministically.
8. Ask the assistant a question about real history and verify the answer against the data.
9. Invite a trainer, accept the invitation, grant training scope, receive an assigned routine, and revoke access.
10. Invite a nutritionist, propose a nutrition target, accept or override it, and revoke access.
11. Export all member data and verify structure and provenance.
12. Create a public profile, set it private, verify a friend cannot see it, switch to friends, send and accept a request, verify only the shared streak is visible, then block the member and verify both profiles disappear.
13. Attempt cross-member access, public file access, and assistant access outside granted scopes; all must fail.

### Demo script

Three flagship demos from the dossier, plus the collaboration flow:

1. Import a workout history and make it queryable.
2. Extract a recipe from a document and supervise the result.
3. Ask the assistant a verifiable question and review a proposed action.
4. Invite a professional, grant a scope, receive an assignment, and revoke access.

### Product research outside build acceptance

The dossier's interview plan (40 qualitative interviews) and pricing tests remain valuable but are not required to accept the MVP. They are tracked separately as research tasks.

## Success Criteria

The MVP is accepted when all of the following are true:

- `docker compose up` starts the stack with migrations, seed data, and a usable demo account.
- All acceptance journeys above work end to end in the local environment.
- Automated unit, integration, and end-to-end tests pass in CI or a documented local command.
- The UI is usable and coherent at mobile, tablet, and desktop sizes defined in `DESIGN.md`, in both light and dark themes.
- Import preview, provenance, duplicate handling, and batch revert are demonstrably correct.
- Nutrition calculations are deterministic, and estimates are visibly marked.
- AI recipe extraction never persists unconfirmed data, and the assistant cannot bypass authorization.
- Professional access is scope-limited, auditable, and revocable immediately.
- Export produces a usable CSV/JSON archive with provenance.
- No secrets are committed; uploaded files are private; cross-member access tests fail closed.
- The repository documents setup, verification, architecture, and known limitations.

## Notes

### Source material

- `input_discovery/FitOS_dossier_discovery_y_definicion.md` is the consolidated discovery source. It remains a working document and is not rewritten by this brief.
- `input_discovery/stitch_fitos_wellness_hub/` contains the updated Stitch set: eight screens in light and dark, plus the `mineral_wellness` and `mineral_nocturnal_muted` design-system files. They defined the original visual direction, now superseded by `DESIGN.md` v3.0; their clinical persona and security claims are mock content, not product scope.
- The visual direction is the **nature** system of `DESIGN.md` v3.0 (propose `nature-overhaul`, v0.10.0): wood-toned light canvas, warm charcoal dark theme, sage action color, terracotta attention color, Fraunces for headings and numbers, Figtree for interface text, own SVG charts where the number leads and the chart gives context, light default with a dark alternative (no automatic or system mode). It replaces Mineral Wellness (Newsreader + Geist). Semantic token roles, accessibility rules, and responsive behavior are the stable contract; exact palette values may still be refined.

### Confirmed decisions carried into this brief

- General-public member as the primary user.
- Training covers strength and cardio.
- Nutrition is focused on tracking, not planning.
- Import is a central differentiator, with both generic and provider-specific paths.
- Initial platform is a responsive webapp.
- Professionals are invited by the member and do not own member data.
- Nutrition works independently of training.
- Full dossier MVP is the target, including basic professional collaboration.
- Stack: FastAPI + Next.js + PostgreSQL, self-hosted via local Docker Compose.
- Auth: email/password + Google OAuth.
- Food data: Open Food Facts + manual foods.
- AI: provider-agnostic adapter.
- Product UI: Spanish-first, i18n-ready.
- Visual direction: nature (`DESIGN.md` v3.0), light default with a warm charcoal dark theme.

### Scope guardrail

The full MVP plus self-hosted operations is ambitious for a solo, 8–12 week part-time build. If the schedule slips, the recommended descope order is:

1. Dark theme (keep light complete and token-driven so dark can be added without rework).
2. Generic CSV/JSON import (keep Hevy/Strong adapters).
3. Professional routine/target assignment (keep read-only scopes, audit, and revocation).
4. Contextual assistant (keep supervised recipe extraction).
5. Recipe extraction (keep manual recipes and deterministic nutrition).
6. Friend requests/notifications (keep the public profile, privacy controls, training streak,
   and ship friends in the next phase).

This is a risk-management order, not a change to the agreed MVP target.
