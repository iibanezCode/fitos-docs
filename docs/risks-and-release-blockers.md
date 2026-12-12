# Risks and Release Blockers

All product, technical, and design questions are resolved; the decisions live in the
relevant documents. This file keeps the risks, the release blockers, and the remaining
research tasks.

## Blocking Next Phase

No item blocks creating the repository harness or starting the first vertical slice.

Resolved for the local MVP, with pre-release follow-ups only:

- **Open Food Facts:** ODbL attribution, the 24-hour product cache, no search cache, and
  the manual-food fallback are settled for local use. Commercial distribution and any
  derived-database obligations still need review before a public release.
- **Google OAuth:** the localhost callback with test users is sufficient for the local
  MVP. Production consent-screen, privacy-policy, and verification requirements remain
  pre-release checks.

The following still require external review before a real-user or public release:

- GDPR legal basis, consent wording, retention schedule, and data-processing agreements.
- Security review of authentication, authorization, file upload, and deletion.

See `docs/release-readiness.md` for the actionable GDPR and security checklists.

## Implementation Decisions

Resolved before implementation. Record each as a short ADR when its area starts:

1. AI provider: resolved. DevExpert Inference is the default behind the provider-agnostic
   adapter; model ids come from environment variables and are chosen after a smoke test.
2. Recipe extraction input: resolved. Text extraction first for PDFs, multimodal fallback
   when text is empty, short, or garbled; photos and scans go directly to multimodal.
3. Confidence: resolved. Per-field 0–1; below 0.8 requires explicit review, and a required
   field below 0.5 blocks confirmation.
4. Import fixtures: resolved. Frozen synthetic Hevy and Strong workout CSVs plus a
   MyFitnessPal nutrition CSV with documented columns, units, and ISO dates.
5. Nutrition targets are manual in the MVP. The override copy is resolved: "Has ajustado
   el objetivo propuesto. Tu profesional verá el objetivo final, no los cambios
   intermedios." Formula-based targets stay post-MVP.
6. Seed exercise dataset: resolved. An original hand-curated list of about 100 common
   exercises, written in the repo; no licensed database or attribution dependency.
7. File retention: resolved. Source files kept for 90 days or until the batch or member is
   deleted; original payload JSONB stays with the imported record after revert.
8. Auth defaults: resolved. Password minimum 12 characters with no forced composition;
   Argon2id; access token 15 minutes; refresh token 30 days with rotation; login 5
   attempts per minute per IP and email.
9. Backups: resolved. age-encrypted local `pg_dump` and MinIO archive, with a restore
   script verified once before the demo.
10. Libraries: resolved. Own SVG chart components in `app/ui/` (no chart library),
    next-intl for i18n with Spanish as the default locale.
11. API client: resolved. openapi-typescript for types plus openapi-fetch for calls.
12. Assistant conversations: resolved. Retained for 90 days after the last message, then hard-deleted with
    their message content; only an expiry audit event remains. Member deletion is immediate.
13. Google OAuth: resolved. Backend callback at
    `http://localhost:8000/api/v1/auth/google/callback` with state and PKCE. Linking
    requires a verified Google email matching a verified existing email; otherwise sign
    in first and link from Ajustes > Seguridad.
14. Audit deletion: resolved. Replace the member id with a random per-account pseudonym,
    keep event type and timestamps for 12 months, and drop free-text details.
15. Import limits: resolved. 25 MB and 50,000 rows per file, 5-minute processing ceiling per
    batch.
16. Demo seed data: resolved. One rich member (8 weeks of training, 14 days of meals,
    measurements, an import, a public profile, a friend, one professional relationship),
    a professional account, and a second free member.
17. Moderation owner: resolved. The operator is the solo developer; each report is
    emailed with its details and triaged out-of-band. There is no admin console or admin
    role in the MVP.
18. Weekly streak: resolved. Training only, completed weeks only, Monday–Sunday in the
    member's timezone, session start time, strict reset on a missed week, immediate
    recompute after deletion or revert, and the target locked at week start.
19. Handle policy: resolved. Lowercase, 3–30 characters, letters, numbers, underscore,
    and hyphen only; must start with a letter; reserved names blocked; changeable at most
    once per 30 days; old links resolve to a safe not-found.
20. Public-profile gate: resolved. Public profiles are disabled by default and enabled by
    config flag only after blocking, reporting, the privacy matrix, the preview,
    `noindex`, deletion and export coverage, and rate limiting all work. Reports keep a
    public-profile snapshot for 12 months and are anonymized on account deletion.
21. Export coverage: resolved. The export includes the member's own profile, friendships,
    friend requests, blocks, reports they filed, and assistant conversations as text plus
    the supervised action state. It excludes reports about the member, operator notes,
    provider ids, token counts, and cost metadata.
22. The free import allowance is 3 batches or 5,000 accepted rows per calendar month in
    the member's timezone; batches count on confirmation. The cap message is resolved:
    name the limit and reset date and confirm that existing data and export remain
    available.
23. The coach active-client cap is 20 for the MVP; revisit it only as a deliberate
    product or pricing decision.
24. Seeded plans: resolved. Show plan names and entitlements labeled "Plan de
    demostración — sin cobro", never prices, billing dates, or checkout controls.
25. Grace-period banner: resolved. The professional sees it in Perfil and a compact
    banner in Clientes; the member sees "Pro por tu coach" in Ajustes > Plan without a
    countdown.

## Later / Not MVP

- HealthKit, Health Connect, wearable sync, and direct provider APIs.
- Native iOS/Android apps.
- Automatic bidirectional synchronization.
- Marketplace, professional discovery, real payment processing, checkout, invoices,
  tax handling, and financial reporting. Plans and entitlements are seeded for the
  demo; billing is post-MVP.
- Chat, video, and real-time messaging.
- Meal planning, diet generation, and menu optimization.
- Clinical diagnosis or medical recommendations.
- Universal sport coverage.
- Public API, admin backoffice, public activity feed, leaderboards, challenges, or real-time messaging.
- Semantic retrieval with pgvector unless a concrete use case appears.
- Background workers/queues for imports and AI.
- Multi-language UI beyond i18n readiness.
- Public production deployment and operational SLAs.

## Assumptions

- The primary user is a general-public member in Spain, using Spanish-first UI.
- Training covers strength and cardio; nutrition is tracking-focused.
- Professionals are invited by the member and never own member data.
- Trainer assignment and nutritionist daily target proposals are in the MVP. Full meal-plan assignment is a later evolution, not MVP scope.
- The target is the full dossier MVP, built by one person in 8–12 weeks part-time.
- The stack is FastAPI + Next.js + PostgreSQL, self-hosted locally with Docker Compose.
- Email/password and Google OAuth are both required.
- Open Food Facts plus manual foods is sufficient for MVP nutrition data.
- AI is accessed through a provider-agnostic adapter with DevExpert Inference as the default.
- Import fixtures are synthetic and documented; no real member exports are used.
- The local Docker Compose environment is the acceptance and demo environment.
- The visual direction is `DESIGN.md` v3.0 (nature-overhaul), which replaces the Stitch-derived "Mineral Wellness". The Stitch set's clinical persona, telemetry, and security claims are mock content and must not expand product scope. The exact palette may still be refined through semantic tokens.
- Light is the default theme; dark (warm charcoal) is a supported alternative, chosen explicitly, with no automatic or system mode. While dark is in scope, feature work is not complete until it has been checked in both themes.
- No real users, production traffic, or legal compliance review are part of MVP acceptance.

## Accepted Limitations

- Generated concept images are unavailable because the image provider failed
  authentication. Tokens, screen patterns, and written design guidance are authoritative;
  concept images were optional inspiration and do not block design or implementation.

## Risks

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Full MVP + self-hosted ops overruns 8–12 weeks | High | High | Vertical slicing, explicit descope order, no Redis/Celery, no pgvector, local-only deployment. |
| Synthetic import fixtures do not match provider exports | High | High | Versioned fixtures, per-fixture format notes, parser versioning, a clear unsupported-format path, and a manual verification checklist. |
| AI invents ingredients, quantities, or nutrients | Medium | High | Structured outputs, per-field confidence, deterministic nutrient calculation, mandatory review, validation tests. |
| Prompt injection in uploaded documents | Medium | High | Treat document text as untrusted; no write tools from extraction; allowlisted assistant tools; content isolation. |
| Nutrition estimates look exact | High | Medium | Mark estimates, show source and confidence, separate exact vs estimated values in UI. |
| Authorization leak or IDOR between members | Medium | High | Deny by default, resource-level checks, authorization matrix tests, negative tests, audit. |
| Revoked professional retains access through a token or cache | Medium | High | Database-backed grant checks on every request, re-check at commit, UI refetch, revocation tests. |
| Self-hosted auth has a security flaw | Medium | High | Argon2id, short-lived tokens, rotation, CSRF/origin checks, rate limits, security review, no secrets in git. |
| Health data triggers GDPR obligations | High | High | Privacy-by-design, least privilege, private files, deletion/export, audit; legal review before real users. |
| Open Food Facts licensing or quality blocks use | Medium | Medium | ODbL attribution and local-use caching are settled; allow manual foods and corrections; review commercial distribution and derived-database obligations before a public release. |
| Google OAuth setup or verification blocks login | Medium | Medium | Keep email/password as a complete fallback; use test users locally; complete production consent-screen, privacy-policy, and verification checks before a public release. |
| Synchronous imports time out on large files | Medium | Medium | Strict file-size limits, streaming parse where possible, clear error, worker as a later extension. |
| File upload vulnerability | Medium | High | MIME/extension/size validation, content sniff, private buckets, no public URLs, authorized downloads, optional malware scan. |
| Account deletion or export is incomplete | Medium | High | Explicit data inventory, cascade tests, object-storage cleanup tests, export completeness checklist; include social profiles, friendships, and blocks. |
| Public profile leaks health data | Medium | High | Share only allowlisted fields, never calories/weight/meals/measurements, private by default, preview before publish, authorization matrix tests. |
| Quick entries weaken nutrition data quality | Medium | Medium | Badge them everywhere, exclude them from recipe ingredients, never present them as food, and keep them out of claims about provenance. |
| Camera barcode scanning fails on the local demo | Medium | Medium | Typed-code and manual-food fallback always available; document HTTPS or localhost before implementation and test on a real phone. |
| Weight trend framing causes anxiety or overreaction to noise | Medium | Medium | Show a smoothed trend with a plain-language method, no goal date or prediction, no good/bad labels, and never treat a missing day as zero. |
| Friends' streaks encourage overtraining or disordered logging | Medium | High | Share weekly training consistency, not daily calorie/nutrition streaks; no leaderboard or loss pressure; allow hiding the social card. |
| Harassment or unwanted contact through social features | Medium | Medium | Mutual friend requests, block and report, no direct messaging in the MVP, rate limits, manual moderation and audit. |
| Social layer expands scope beyond the 8–12 week budget | High | High | Keep the privacy matrix and training streak first; follow the canonical descope order in `docs/mvp-scope.md`; defer friend requests and their in-app notifications before any privacy or blocking control. |
| Design drifts between screens | High | Medium | Semantic tokens in one theme layer, shared components, visual review in feature acceptance, no raw hex in feature code. |
| Mobile navigation chrome exceeds 390 px | Medium | Medium | Top bar capped at three trailing controls, no text badges, title truncates first; test at 390×844 with the longest Spanish labels. |
| Tab state or back behavior is lost between screens | Medium | Medium | Per-tab stack and scroll restoration, URL-addressable in-tab state, push/replace rules, and the navigation acceptance checks in `docs/information-architecture.md`. |
| Design direction changes late | Medium | Medium | Direction is confirmed in `DESIGN.md` v3.0; semantic roles stay stable and palette refinements are theme-only plus contrast/visual checks. |
| Clinical content or security claims are copied from reference screens | Medium | High | `DESIGN.md` explicitly separates visual reference from product scope; privacy copy must match the implemented security model and pass review. |
| Light and dark themes drift apart | Medium | Medium | One component set, two token mappings; both themes checked in feature acceptance; screenshot review of primary screens. |
| Dependency or version churn breaks the build | Medium | Medium | Pin versions, lockfiles, Docker images, renovate/manual review, reproducible compose. |
| Plan gating is enforced only in the UI | Medium | High | Resolve entitlements server-side on every gated operation; authorization matrix tests for the assistant, AI recipe extraction, invitations, and imports. |
| Coach plan lapse locks clients out of their own data | Medium | High | Pro gating never blocks reading or exporting existing data; linked clients keep access through the 14-day grace period, then lose only pro features. |
| Free tier feels punitive or broken | Medium | Medium | Keep all tracking and Comunidad free; show an upgrade explanation instead of an error; seed both free and pro demo accounts. |
| Import cap blocks a demo or evaluation | Medium | Medium | Seed a pro account for the demo, keep the free cap generous, and show the remaining allowance before upload. |
| Seeded plans are mistaken for real billing | Low | Medium | Label the demo plan clearly, render no prices, never render a checkout, and document the post-MVP billing scope. |
| AI provider outage or missing key blocks core flows | Medium | High | AI is a pro feature but never a dependency for logging, imports, or history; provide an in-context fallback and a clear state; use a fake provider in tests. |
| API key leaks to the browser, logs, or errors | Low | High | Server-only adapter, no `NEXT_PUBLIC_*` AI vars, constant error messages, secret review in every AI feature. |
| AI cost grows unexpectedly | Medium | Medium | Token/cost logging, per-operation limits, small models for extraction where possible, usage caps. |
| Test suite becomes flaky or slow | Medium | Medium | Separate unit/integration/E2E, fixed fixtures, fake AI provider, deterministic dates/timezones, CI time budget. |
| Solo developer illness or context loss | Medium | High | Durable docs, small commits, PROGRESS/feature state later, reproducible setup, demo script. |
| Local-only demo hides real deployment issues | High | Low | Explicitly out of scope; document the gap and keep configuration environment-driven. |
| Browser/device coverage is too narrow | Medium | Medium | Test 390×844, 768×1024, 1280×800+; keyboard and touch checks; no unsupported browser promises. |

## Research Tasks

1. Design synthetic Hevy, Strong, and MyFitnessPal-style fixtures with documented
   assumptions; do not collect or ship real member exports.
2. Open Food Facts: local attribution, rate limits, and caching are settled. Review
   commercial distribution and any derived-database obligations before a public release.
3. Verify whether BEDCA has an API or usable license; keep it out of MVP unless clear.
4. Run the dossier's qualitative interviews before making pricing or market claims.
5. Validate the uncertainty wording for estimated values and how members react to manual
   nutrition targets.
6. Build a small AI evaluation set of recipes/documents with expected fields and acceptance thresholds.
7. Obtain legal/privacy review before any real-user or public release, using the GDPR
   checklist in `docs/release-readiness.md`.
8. Google OAuth: the localhost callback and account-linking behavior are documented.
   Complete production consent-screen, privacy-policy, and verification checks before a
   public release.
9. Complete the security checklist in `docs/release-readiness.md` and commission an
   independent review before a public release.
10. Compare concrete competitor flows for import, export, and professional revocation.
11. Test pricing hypotheses only after the MVP demonstrates the core loop.
