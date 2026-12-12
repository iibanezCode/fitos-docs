# Technical Discovery

## Product Surface

- Responsive web application, Spanish-first UI with i18n-ready copy.
- Member surface: onboarding, daily dashboard, training, nutrition, imports, assistant,
  recipe extraction, progress, settings, export, privacy, plan status.
- Plans surface: seeded entitlement state shown in Ajustes and Perfil; no checkout.
- Social surface: opt-in public profile, mutual friends, shared training streaks, and privacy controls.
- Professional surface: invitations, client list, client detail limited by scopes, routine assignment, nutrition-target proposals.
- Viewports: 390×844 mobile, 768×1024 tablet, 1280×800+ desktop. Touch and keyboard input both matter.
- No native app, no offline-first requirement, no real-time collaboration.
- Local Docker Compose is the acceptance and demo environment. Public production hardening is out of scope.

## Candidate Stack

The stack below is the committed direction. Versions are pinned at implementation time to current stable releases; they are not guessed here.

| Layer | Choice | Why |
| --- | --- | --- |
| Frontend | Next.js App Router + React + TypeScript | Responsive webapp, routing, server components, strong ecosystem. |
| Styling | Plain CSS with semantic custom properties + own `app/ui/` component layer | Semantic CSS variables and accessible components without a heavy design system. Light and dark themes share one component set. |
| Typography | Fraunces + Figtree via `next/font/google` | Fraunces for headings and numbers, Figtree for interface text; self-hosted fonts avoid layout shift. |
| Frontend data | TanStack Query + typed API client | Explicit server-state handling and cache invalidation after writes. |
| Forms/validation | React Hook Form + Zod | Shared client-side validation with clear field errors. |
| i18n | next-intl | Spanish-first with message catalogs ready for another locale. |
| Charts | Own SVG components in `app/ui/` (no chart library) | Accessible, composable progress charts with a table alternative; entry animation only without `prefers-reduced-motion`. |
| Backend | Python + FastAPI | Learning goal outside Spring Boot; strong typing, OpenAPI and async support. |
| Validation | Pydantic v2 | Request/response contracts and parser output validation. |
| ORM/migrations | SQLAlchemy 2 + Alembic | Explicit relational model and versioned schema. |
| Database | PostgreSQL | Transactions, constraints, JSONB for provenance payloads. |
| Files | MinIO (S3-compatible) | Self-hosted private object storage with presigned access. |
| Auth | Argon2id + JWT access/refresh tokens in HttpOnly cookies + Google OAuth | Full control and security learning; social login for general users. |
| Email | Mailpit (local SMTP) | Verification and reset flows without external delivery. |
| Reverse proxy | Caddy | Simple local routing and compression. |
| Backend tests | pytest + httpx | Unit and integration tests, including API contracts. |
| Frontend tests | Vitest + React Testing Library | Component and hook tests. |
| E2E | Playwright | Browser journeys across the responsive matrix. |

### Design token implementation

`DESIGN.md` v3.0 (nature-overhaul: wood-toned light theme, warm charcoal dark theme, sage and terracotta accents, Fraunces + Figtree) is the confirmed visual direction. Keep it isolated from application code:

- Define CSS custom properties with three layers: raw palette, semantic roles, and component tokens.
- Components and pages consume semantic tokens only; no hex values in feature components.
- A palette change must be a theme-layer change plus contrast and visual checks, not a feature rewrite.
- Semantic roles, accessibility rules, and responsive behavior are the stable contract; exact palette values may still be refined.
- Split tokens by theme: colors, shadows and scrim live in `tokens.css` with a light and a dark set; motion, type scale, control heights, z-index and icon sizes live in the theme-independent `scale.css`. The token tests require the same shadow and scrim tokens in both themes.
- The theme has two values, `light|dark`, and light is the default. Dark is selected with a `class="dark"` strategy on `<html>` from the member's explicit setting; there is no automatic `prefers-color-scheme` switch and no system option. The last choice is also kept in a cookie that a script reads before hydration, so no page flashes the wrong theme, sign-in and registration included. This needs no backend or contract change.
- Load Fraunces and Figtree with `next/font/google` (self-hosted at build time, `display: swap`) and expose them as `--font-fraunces` and `--font-figtree`. Geist and Newsreader are no longer loaded.
- Shared components live in `app/ui/` with their own `ui.css` and `ui-*` classes (Button, Dialog, Card, Field, Stat, Meter, Badge, Callout and the chart family). Feature CSS does not define buttons, fields or dialogs; a missing variant is added to `ui/`, not built in a screen. `Dialog` uses the native `<dialog>` with `showModal()`.
- Charts are own SVG components in `app/ui/` (`ChartFrame`, `LineChart`, `BarChart`, `Sparkline`, `Ring`, `Meter`, `ChartTooltip` and one `DataTable`). They read the same semantic tokens and switch with the theme; no hard-coded light-mode chart colors. They show the value on hover, touch and keyboard (arrows move, Escape hides) and animate on entry only without `prefers-reduced-motion`. There is no range selector.
- Use lucide-react at a fixed 1.5 px stroke. Do not mix icon sets.
- Add a small visual regression check for the primary screens in both themes once the UI stabilizes.

### Navigation implementation

- One shell component per viewport: desktop sidebar, tablet icon rail, mobile bottom
  bar. They share the route table, not the layout.
- Select the tablet rail with width **and** height (`min-width: 768px` and
  `min-height: 600px`); short landscape keeps the mobile bottom bar.
- Tab roots use `replaceState`; detail routes push. Each tab keeps its own scroll and
  in-tab state.
- In-tab state is URL-addressable (`?fecha`, `?rango`, `?dominio`, `?segmento`) so
  refresh and deep links restore the same view.
- Focused flows hide the bottom bar. Never render a second navigation row as segments.
- Keep routes in one typed map; no hardcoded route strings in components.

### Deliberate simplifications

- **No Redis or Celery in the MVP.** Imports and AI recipe extraction run synchronously with strict limits: a file may be at most 25 MB and 50,000 rows, and processing must finish within 5 minutes. If processing exceeds the budget, the import fails with a clear message rather than blocking indefinitely. A worker can be added later without changing the import contract.
- **No pgvector initially.** The assistant uses structured, authorized queries. Semantic retrieval is added only when a concrete use case justifies it.
- **No microservices.** A modular monolith keeps transactions and local operations manageable.
- **No Kubernetes.** Docker Compose is sufficient for the local acceptance environment.
- **No public file URLs for member data.** Imports, recipe sources, and original uploads are private and served through authorized, time-limited access. No avatar asset is stored; initials render from the display name.

## Architecture

```text
Next.js (web)
   │  typed REST client / OpenAPI
   ▼
Caddy ──> FastAPI (api)
            ├── modules/users
            ├── modules/professionals
            ├── modules/training
            ├── modules/nutrition
            ├── modules/imports
            ├── modules/ai
            ├── modules/plans
            ├── modules/social
            ├── modules/audit
            └── shared (auth, db, storage, config)
   │
   ├── PostgreSQL
   ├── MinIO (private buckets)
   └── Mailpit (local email)
```

Backend modules:

- `users`: accounts, profiles, settings, export, deletion.
- `plans`: plans, seeded subscriptions, entitlement predicates, import allowances, coach client cap, and grace-period evaluation.
- `professionals`: professional profiles, invitations, relationships, grants, assignments.
- `training`: exercises, aliases, routines, sessions, sets, effective-dated weekly session targets, progress queries.
- `nutrition`: foods, nutrients, recipes, meals, snapshots, targets.
- `imports`: upload, detection, parsers, intermediate model, normalization, duplicate detection, preview, persistence, revert.
- `ai`: provider adapter, extraction, assistant tools, supervised actions, cost logging.
- `social`: public profiles, handles, privacy settings, friend requests, friendships, blocks, streak projections, reports.
- `audit`: append-only events and member-visible audit queries.

API conventions:

- REST/JSON under `/api/v1`.
- OpenAPI schema is the contract; the frontend generates types with openapi-typescript and
  calls the API through openapi-fetch.
- Consistent error envelope with a machine-readable code and field-level details.
- Pagination for history lists; explicit sort and filter parameters.
- Idempotency via import-batch ids and explicit confirmation, not implicit retries.
- Every mutating endpoint returns the affected resource and the audit event id where relevant.

## Data and Storage

- PostgreSQL as the system of record. UUID primary keys generated server-side.
- `timestamptz` for all timestamps; UTC storage. Member timezone defaults to `Europe/Madrid` and is used for daily aggregation.
- JSONB columns for `original_payload`, parser mapping, AI recipe extraction metadata, and other provenance structures.
- Check constraints for non-negative quantities, valid enums, and one active nutrition target per member.
- Indexes on member id plus date for sessions/meals, relationship status, grant scope, import batch status, and external ids. Unique index on normalized handle; unique constraints on friendship pairs and block pairs; index on visibility and friendship status for profile reads.
- Private MinIO buckets: `import-sources` and `recipe-sources`. Object keys are namespaced by member id and random ids, never by user-supplied filenames.
- Avatars are generated initials rendered from the display name and a deterministic token color. Nothing is uploaded or stored, so there is no public image asset, processing pipeline, or moderation queue.
- Social tables: `public_profiles` (unique handle), `privacy_settings` (one row per member), `friend_requests`, `friendships` (normalized member pair), `blocks` (normalized pair), and `reports` (reporter, reported member, reason, note, reported handle, public-profile snapshot, state, timestamps). Friendship and block pairs are unique and symmetric; store them once with a canonical ordering to avoid duplicate rows. Report states are `open`, `actioned`, and `dismissed`, changed only by the operator.
- Nutrition tables: `meal_labels` (member, name, position; at most eight per member), `meals` (member, label, date/time), and `meal_items` (food, recipe, or quick-entry inline macros plus the snapshot). Enforce the quick-entry shape with a check constraint: either a food/recipe reference or inline required macros, never both.
- Commercial tables: `plans` (code, client cap, import allowance), `subscriptions` (account, plan, status, period, `grace_until`, source), and `coach_benefits` derived from an active coach subscription plus an active relationship. The free import allowance is 3 batches or 5,000 rows per calendar month, whichever comes first. Entitlements are computed at request time, never trusted from the client. No payment provider ids, invoices, or webhook tables in the MVP.
- Streaks are computed from completed training weeks and the target locked at each week's start, not stored as source of truth. Cache only as a derived projection with an explicit invalidation rule.
- Public profile responses re-check visibility and block status on every request. Any cache carries a short TTL and is invalidated on visibility change, block, or deletion.
- Presigned GET URLs are short-lived (for example 5 minutes). Uploads are validated by MIME type, extension, size, and a content sniff.
- Source files are retained for 90 days by default or until batch/member deletion; deleting a batch deletes its source file. Original payload JSONB is retained with the imported record for provenance.
- Account deletion removes member-owned rows and objects, including public profile, privacy settings, friend requests, friendships, blocks, and assistant conversations with their message content. Moderation reports are reduced to an anonymized record with the report id, category, timestamps, and outcome. Audit events replace the member id with a random per-account pseudonym, keep event type and timestamps for 12 months, and drop free-text details; the pseudonym cannot be resolved back to the person. Legal review may change this before real-user release.
- Moderation reports keep their public-profile snapshot for 12 months, then are purged. Report creation sends an email to the operator; there is no admin console or admin role in the MVP.
- Backups: encrypted local `pg_dump` and MinIO archive using age, with a documented restore script verified once before the demo. No cloud storage or scheduler in the MVP.

## Integrations

### Open Food Facts

- Product search and barcode lookup via the public API, with an explicit user agent.
- Product responses are cached locally for 24 hours; searches are not cached. A 429 or
  timeout is honored with backoff and a clear unavailable state, never a silent empty
  result.
- Attribution "Datos de Open Food Facts (ODbL)" appears in food detail and in Ajustes >
  Datos y privacidad.
- Data is collaborative and may be incomplete or wrong; the UI must show the source and allow correction/manual foods.
- ODbL attribution and terms must be verified before any public distribution; keep attribution visible in the app and docs.
- The public API's rate limits are verified at implementation time; the app always sends
  an explicit user agent.
- Barcode lookup uses the product barcode endpoint; a not-found result offers manual food creation.

### Barcode scanning

- Mobile web camera scanning, with a typed-code fallback and a manual-entry path.
- Camera access requires a secure context: HTTPS or localhost. Document a trusted local HTTPS path (for example mkcert) for phone demos; a phone on plain HTTP over the LAN will not receive permission, and typed-code entry remains the fallback.
- Request permission only after an explicit member action. Denial, unsupported browsers, and unreadable codes fall back without blocking the add flow.
- Decode on the device with the browser's BarcodeDetector (ean_13, ean_8, upc_a) and no third-party library, behind a feature-detect path; where it does not exist (for example Safari and iPhone) the typed code is the only path (10de, D14).
- No image is uploaded or retained for barcode scanning. Decode locally and send only the code.
- Desktop uses typed barcode lookup; webcam scanning is not offered (only touch devices in a secure context scan).

### Hevy and Strong

- File-based adapters only; no official API dependency.
- Fixtures are synthetic; each fixture documents its assumed columns, units, and date
  formats. No real member exports are used.
- Parsers emit the intermediate import record; they never write to business tables.
- Parser versions are recorded in the batch so a future format change is diagnosable.

### MyFitnessPal

- Included with a dedicated adapter and a frozen synthetic fixture that documents its
  assumed columns, units, and date formats.
- The generic CSV/JSON path covers other nutrition exports, with an explicit "unsupported
  format" message.

### Google OAuth

- Authorization Code flow with PKCE where supported.
- Account linking only after verified email match or an explicit confirmation step; no silent linking by email alone.
- Local callback URLs documented; production URLs out of scope.

### AI provider

- One server-only adapter in the FastAPI `ai` module. The browser never calls the
  provider and never sees the key.
- Reference default: DevExpert Inference, OpenAI-compatible at
  `https://inference.devexpert.io/v1`. The adapter remains provider-agnostic; a
  different OpenAI-compatible provider changes environment values, not domain code.
- The app starts and all non-AI flows work without an API key. Missing key, invalid
  key, exhausted quota, provider outage, and malformed output degrade to constant
  safe messages.
- No automatic retries. Explicit timeouts per operation.
- Model output is untrusted: strict JSON, schema validation, size caps, and
  server-side reconstruction of any user-visible entity.
- AI proposes; the member confirms. Deterministic calculations stay in code. In the MVP
  the assistant may propose only logging a meal, creating a routine, or adjusting a
  nutrition target.
- Assistant conversations are retained for 90 days after the last message, then
  hard-deleted with their message content; only an expiry audit event remains. The member
  can delete them at any time.
- AI features require `member_pro` or an active coach benefit; free requests stop at the
  entitlement layer with the upgrade state before any provider call.
- Full contract, environment variables, extraction rules, and test strategy live in
  `docs/ai/`.

### Deferred integrations

HealthKit, Health Connect, Strava, Garmin, Whoop, Apple Health exports, wearable sync, and provider APIs. The domain model leaves room for them, but the MVP does not implement them.

## Authentication and Authorization

### Authentication

- Email/password with Argon2id hashing and per-user salts.
- Short-lived JWT access token (for example 15 minutes) plus rotating refresh token.
- Tokens stored in `HttpOnly`, `Secure` (where HTTPS), `SameSite=Lax` cookies; CSRF protection via origin checks and a double-submit token for state-changing requests.
- Email verification and password reset use single-use, hashed tokens with short TTLs and Mailpit locally.
- Google OAuth via Authlib, backend-owned callback at
  `http://localhost:8000/api/v1/auth/google/callback`, with state and PKCE, then a redirect
  to the app. Link accounts only when the Google email is verified and matches a verified
  existing email; otherwise the member signs in first and links from Ajustes > Seguridad.
- Passwords are at least 12 characters with no forced composition. Argon2id uses library
  defaults with per-user salts.
- Access tokens live 15 minutes; refresh tokens live 30 days and rotate. Absolute session
  limit is 30 days.
- Login is limited to 5 attempts per minute per IP and email, with a progressive delay.
  Registration, reset, invitation acceptance, public profile reads, friend requests, and
  reports are also rate-limited.
- Password reset, email change, and account deletion revoke existing sessions.
- Secrets live in `.env` locally, never in git; `.env.example` documents required values.

### Authorization

- Backend dependency/middleware resolves the actor and resource, then applies the rules in `docs/user-and-access-model.md`.
- Relationship status and grants are read from the database on each request; JWT claims are not authoritative for access.
- Deny by default; return 404/403 without leaking whether another member's resource exists.
- `plans` entitlement checks run after authentication and before the handler for gated features (assistant, AI recipe extraction, professional invitations, assignment, proposal). A free member after a lapsed coach benefit receives the standard upgrade state, not an authorization error.
- Import allowance checks are atomic with batch creation so two concurrent uploads cannot exceed the free cap.
- Coach client-cap checks run when an invitation is accepted and when a relationship is reactivated.
- Professional endpoints require both an active relationship and the specific scope.
- Assistant tools call the same authorization layer; no raw SQL tool is exposed to the model.
- File endpoints verify member ownership or an active grant before issuing a presigned URL.
- Social endpoints re-check visibility, friendship, and block status on every request. Blocking, removal, or a visibility downgrade takes effect immediately and invalidates cached projections.
- No endpoint returns another member's training, nutrition, body, or import data through the social surface. Shared streak and consistency values are computed server-side from an allowlist.
- `noindex` is always set on public profile pages; no sitemap entry, no directory or search endpoint.

## Deployment and Operations

Docker Compose services:

| Service | Purpose | Notes |
| --- | --- | --- |
| `db` | PostgreSQL | Named volume, healthcheck. |
| `minio` | S3-compatible storage | Named volume, healthcheck. |
| `minio-init` | Bucket creation/policies | One-shot job. |
| `mailpit` | Local SMTP + web inbox | Development only. |
| `backend` | FastAPI API | Runs migrations or waits for a migrate job. |
| `frontend` | Next.js | Talks to backend through Caddy. |
| `caddy` | Reverse proxy | Single entry point for the demo. Serves a minimal static error page (`handle_errors`) for 502 and 503. |
| `migrate` (optional) | Alembic upgrade | One-shot, ordered before backend. |
| `seed` (optional) | Demo data | Explicit command, not automatic in production. |

Operational rules:

- One-command startup: `docker compose up --build`.
- Healthchecks gate dependent services; no sleep-based startup.
- Migrations are explicit and repeatable; seed data is idempotent.
- Ports are documented and configurable to avoid collisions.
- Logs go to stdout as structured JSON.
- Local-only TLS is optional; Caddy handles routing. No public domain or certificate automation is required.
- Error pages: the web app has its own `not-found`, `error`, `global-error` and `loading` pages in Spanish; Caddy's `handle_errors` serves a minimal static page (inline styles, no fonts, no app) for 502 and 503. `/` keeps answering 200 so the frontend healthcheck stays healthy.
- A `make demo-reset` or equivalent command rebuilds volumes and reseeds demo data.
- Backups and restore are documented even in the local environment.

## Testing and Verification

### Backend

- Unit tests for parsers, normalization, unit conversion, duplicate heuristics, nutrition calculations, target calculations, meal-label constraints, quick-entry shape, weight trend, adherence denominators, entitlement predicates, grace-period boundaries, and permission predicates.
- Integration tests for entitlement enforcement: free vs pro assistant access, free import allowance, coach benefit inheritance, coach lapse during grace, and coach-cap rejection at invitation acceptance.
- Golden-file tests for Hevy, Strong, MyFitnessPal, and generic import fixtures.
- Integration tests against a disposable PostgreSQL instance for imports, batch revert, meal snapshots, grants, revocation, and audit.
- API contract tests from the OpenAPI schema.
- Authorization matrix tests: every role × scope × resource combination, including IDOR attempts.
- Social privacy matrix tests: private, friends, and public visibility crossed with friend, non-friend, blocked, and anonymous viewers; verify allowlisted fields only and immediate effect of blocking or visibility changes.
- Friendship state-machine tests: request, accept, decline, cancel, remove, block, unblock, and duplicate requests.
- AI tests use a fake provider; a small live smoke test is optional and never required for CI.

### Frontend

- Component tests for forms, validation, permission-aware navigation, and import review.
- E2E Playwright journeys for the acceptance scenarios in `docs/build-brief.md`.
- Responsive checks at 390×844, 768×1024, and 1280×800.
- Theme checks for every primary screen in light and dark; no light-only charts, images, or borders.
- Accessibility checks with axe on primary screens; keyboard-only pass on the main flows.

### Data quality

- Nutrition golden cases with known ingredients and expected macros.
- Import fixtures cover missing ids, unknown exercises, unit variants, duplicates, malformed rows, and timezone offsets.
- Revert tests cover manual edits, partial failures, and batch-level atomicity.

## Observability

- Structured JSON logs with request id, route, status, latency, and pseudonymous actor id.
- Health endpoints: liveness and readiness (database and storage checks).
- Audit events for security-relevant actions; member-visible audit view.
- AI usage log: provider, model, operation, token counts, latency, estimated cost, and whether the result was accepted. No raw health data in logs unless required for debugging and documented.
- Import metrics: batch size, parse duration, accepted/rejected counts, failure reason.
- No full APM or distributed tracing in the MVP; add later if the local demo is stable.

## Constraints

- Solo developer, 8–12 weeks part-time.
- Local Docker Compose only; no public deployment, SLA, or production hardening.
- Imports use synthetic fixtures; real Hevy/Strong/MyFitnessPal exports are out of scope for the MVP.
- No Redis/Celery, no pgvector, no microservices, no Kubernetes.
- Spanish-first UI; English project documents.
- Health data is sensitive: privacy-by-design, least privilege, private files, and audit are required even locally.
- Camera access requires a secure context; the local demo uses a trusted HTTPS certificate (for example mkcert) or localhost for barcode scanning, with typed-code entry as the fallback.
- Legal/GDPR review is not part of the MVP but must happen before any real-user or public release.
- Open Food Facts data quality and licensing must be verified before distribution.
- AI output is untrusted: structured outputs, validation, confidence, and human confirmation are mandatory.
- Google OAuth introduces an external dependency; local email/password must remain a complete fallback.

## Technical Decisions

Resolved before implementation. Record each as a short ADR when its area starts:

- AI provider: resolved. DevExpert Inference is the default behind the OpenAI-compatible
  adapter, with model ids from environment variables chosen after a smoke test. Provider
  choice remains swappable.
- Recipe extraction input: resolved. PDFs use text extraction first, then multimodal
  fallback when the text is empty, short, or garbled; photos and scans go directly to
  multimodal input. No separate OCR pipeline is required.
- Confidence: resolved. Per-field 0–1. Fields below 0.8 require explicit review, and a
  required field below 0.5 blocks confirmation.
- Import fixtures: resolved. Frozen synthetic Hevy and Strong workout CSVs plus a
  MyFitnessPal nutrition CSV, with documented columns, units, and ISO dates. No real
  member exports are collected or shipped.
- Nutrition targets are manual in the MVP: the member enters daily calories and macros,
  and a nutritionist may propose a target that the member accepts, overrides, or
  rejects. No formula-based or activity-factor target calculation ships in the MVP.
- Open Food Facts: resolved. Attribution in food detail and Ajustes > Datos y privacidad;
  product responses cached for 24 hours, searches not cached; 429 and timeouts handled
  with backoff.
- File retention: resolved. Source files are kept for 90 days or until the batch or
  member is deleted; original payload JSONB stays with the imported record for
  provenance.
- Password, token, and rate-limit defaults: resolved. Password minimum 12 characters with
  no forced composition; Argon2id; access token 15 minutes; refresh token 30 days with
  rotation; login 5 attempts per minute per IP and email.
- Backup encryption: resolved. age-encrypted local dumps and MinIO archive, with a restore
  script verified once before the demo.
- Chart and i18n libraries: resolved. Own SVG charts in `app/ui/` with accessible table
  alternatives (no chart library); next-intl with Spanish as the default locale.
- API client: resolved. openapi-typescript for types plus openapi-fetch for calls.
- Seed exercise dataset: resolved. An original, hand-curated list of about 100 common
  exercises with factual attributes, written in the repo; no licensed database or
  attribution dependency.
- Import size and time limits: resolved. 25 MB and 50,000 rows per file, 5-minute
  processing ceiling per batch.
- Demo seed data: resolved. One rich member with 8 weeks of training, 14 days of meals,
  measurements, an import, a public profile, a friend, and one professional relationship;
  plus a professional account and a second free member.
- Assistant conversation retention is resolved: 90 days after the last message, then
  hard-deleted with content; only an expiry audit event remains. Member deletion is
  immediate.
- Public profile and handle resolution: 60 requests per minute per IP. Friend requests:
  10 per member per day and 3 per target per month. Reports: 5 per member per day, with at
  most one open report per reporter-target pair. Blocks are not rate-limited. Public
  profiles sit behind a config flag, off by default, and turn on after the trust-and-safety
  gate passes; each member still opts in and starts private.
- Notifications are in-app; professional invitations and security events also send email.
  Friend-request notifications appear in the notification center at
  `/app/notificaciones`. Streak-pressure notifications are out.
- Transactional email (verification, reset, sign-in security, professional invitation,
  and moderation reports) uses the same Spanish message catalog as the UI. There is no
  per-email or per-recipient language setting in the MVP.
- Streak calculation is settled: training only, completed weeks only, Monday–Sunday in
  the member's timezone, session start time, strict reset on a missed week, immediate
  recompute after deletion or revert, and the target locked at week start.

Resolved for the local MVP, with pre-release follow-ups only:

- Open Food Facts: attribution, caching, and manual fallback are settled; commercial
  distribution and derived-database obligations need review before a public release.
- Google OAuth: localhost callback and test users are documented; production
  consent-screen, privacy-policy, and verification requirements remain.

Not blocking the harness, but blocking real-user release:

- GDPR legal basis, consent wording, retention schedule, and data-processing agreements.
- Independent security review of file upload, authentication, and authorization.

See `docs/release-readiness.md` for the actionable checklists.
