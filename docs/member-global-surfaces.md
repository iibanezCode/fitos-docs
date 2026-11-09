# Member Global Surfaces: Importar, Asistente, Comunidad, Ajustes

Status: settled for implementation. These are the four destinations that sit outside the member
tab bar. They are occasional surfaces, not daily tabs. This follows the same method as
`docs/hoy-dashboard.md`, `docs/entreno-tab.md`, `docs/nutricion-tab.md`,
`docs/progreso-tab.md`, and `docs/professional-tabs.md`.

## Purpose and constraint

The four daily jobs live in the tab bar. These four surfaces support them without
competing for a tab slot.

- **Importar** brings external history into the member's account with provenance.
- **Asistente** answers questions over authorized member data when the account is pro.
- **Comunidad** manages the opt-in social layer: friends, public profile, privacy.
- **Ajustes** manages the account, privacy, plan, and data portability.

Hard constraints:

- None of these surfaces is a primary tab or a dashboard. Each is a focused route with a
  back action on mobile.
- Importar is available on every plan, with a free allowance. Asistente requires pro.
  Comunidad and Ajustes are available on every plan. Export and deletion are never gated.
- The assistant never writes without confirmation and never sees data outside the
  member's own authorized scope.
- Comunidad never exposes health data. Only the allowlisted public fields are shareable.
- Ajustes never hides export or deletion behind a plan or a support request.
- No public feed, leaderboard, challenge, direct messaging, marketplace, or chat.
- No checkout in the MVP. Plan status is read-only.

## Jobs

1. "I have a Hevy/Strong/CSV export; bring it in without losing where it came from."
2. "I uploaded a file with problems; show me what will happen before it happens."
3. "I want to undo an import without destroying the edits I made afterwards."
4. "Ask a question about my own training and nutrition and get an answer with sources."
5. "Let a proposal from the assistant wait for my approval, never write silently."
6. "Share a training streak with friends without exposing my body or nutrition."
7. "See exactly what other people see before I make my profile visible."
8. "Find and change my plan, privacy, security, and data settings in one place."
9. "Take my data out or delete my account without asking anyone."

## Cross-app patterns

| App | Relevant pattern | Take | Avoid |
| --- | --- | --- | --- |
| Hevy / Strong | Export files, workout history import. | Explicit source label and imported badge. | Silent merge that rewrites history. |
| MyFitnessPal | Nutrition diary import, serving mapping. | Preview and mapping step. | Assuming a single fixed column layout. |
| Strava | Activity import, privacy zones. | Clear source and visibility controls. | Social feed and segment competition. |
| Apple Health | Permission-scoped data, export. | Explicit scope and a data inventory. | Implicit background sync. |
| ChatGPT / Copilot | Conversational answers with citations. | Scope statement, suggested questions, visible sources. | Unbounded tool access and silent actions. |
| Notion AI | Proposed edits before applying. | Supervised action cards. | Writing into the document without approval. |
| BeReal / Instagram | Friends and public profiles. | Mutual friends and per-field visibility. | Public metrics, follower counts, and ranking. |
| 1Password / Linear settings | Grouped settings with search. | Clear sections and immediate save feedback. | Dense ungrouped settings walls. |

Filter: if a pattern requires a feed, ranking, chat, payments, or background access, it
is not in the MVP.

## Surface structure

```text
Desktop sidebar > Herramientas ──> Importar · Asistente · Comunidad
Tablet top-bar overflow ──> Importar · Asistente · Comunidad
Mobile avatar menu > Herramientas ──> Importar · Asistente · Comunidad
Mobile top bar (pro) ──> Asistente shortcut
Hoy data card ──> Importar
Contextual "Preguntar" ──> Asistente
Avatar menu > Cuenta (mobile) / account row (desktop, tablet) ──> Ajustes
Top-bar bell ──> Notificaciones
```

Each surface is a full-screen route on mobile and a focused panel or page on desktop.
The canonical entries above are fixed; discovery entries on Hoy and in empty states are
additional, not replacements.

- **Importar**: source status, upload, recent batches, review, batch detail, revert.
- **Asistente**: conversation, suggested questions, answer with sources, supervised
  actions, upgrade state.
- **Comunidad**: friends, requests, public profile preview, privacy controls, blocks,
  reports.
- **Ajustes**: profile, preferences, security, professionals, social privacy, plan, data
  and privacy.

## 1. Importar

### Structure

- Header: "Importar" plus a one-line explanation of what import does and does not do.
- Plan allowance: current plan, remaining free imports, upgrade link when the allowance
  is low or exhausted. Imports are never fully blocked.
- The free allowance is **3 batches or 5,000 rows per calendar month**, whichever is
  reached first. A batch counts against the allowance when it is confirmed, not when it
  is uploaded. Rows count as accepted records in the confirmed batch. The counter resets
  at 00:00 on the first day of the member's profile calendar month and timezone.
- Upload: drag/drop or file picker, accepted formats, size limit, source hint.
- Recent batches: source badge, status, counts, date, and a link to detail.
- Review: mapping, duplicates, low-confidence records, validation errors, and a summary
  of what will be created, skipped, or merged.
- Confirmation: explicit, with counts and a plain-language consequence summary.
- Batch detail: per-record provenance, source values, canonical values, and status.
- Revert: explains what will be removed and what will be preserved because it was edited.

### Jobs and flow

1. Choose a file or drag it in.
2. Detect the source (Hevy, Strong, MyFitnessPal, generic CSV, generic JSON) or ask.
3. Parse into the intermediate import model.
4. Normalize names, units, dates, and timezones.
5. Detect duplicates and low-confidence records.
6. Show a preview with per-record decisions.
7. Confirm explicitly.
8. Import atomically, preserve provenance, and show the batch.
9. Revert later; edited records survive and are reported as
   `reverted_with_local_changes`.

### Rules

- Every imported record keeps its source and original values.
- A batch is atomic: confirm all accepted records or nothing.
- Reverting a batch never deletes a record that the member edited after import; it
  becomes a local record with a `reverted_with_local_changes` status.
- Imported sessions, meals, and body measurements are fully editable, like manual
  records.
- Duplicate detection never merges silently. The member chooses skip, replace, or keep
  both where the domain allows.
- Low-confidence fields are visibly marked and require review.
- The free allowance is a server-side constant (3 batches or 5,000 rows per calendar
  month). The UI shows the remaining count before upload, warns before an upload that
  would exceed it, and blocks confirmation. The allowance is consumed when the batch is
  confirmed.
- Import never calls AI to invent values. AI recipe extraction is a separate, pro-only
  path.
- No background sync, no provider connection, no OAuth to Hevy/Strong/MyFitnessPal.
- Source files are private and deleted with the batch or after the retention window.

### States

- No imports yet: formats, a short explanation, and a sample file link.
- Detected source with warnings: show the warnings before mapping.
- Unsupported format: explain what is supported and offer generic CSV mapping.
- Allowance exhausted: keep the screen usable; show when the allowance resets or how to
  upgrade. Do not discard the selected file silently.
- Partial failure: keep the batch in a failed state with a retry and a clear explanation.
- Reverted batch: show the preserved local edits and link to them.

## 2. Asistente

### Structure

- Header: "Asistente" plus the active scope statement ("tus datos de entrenamiento,
  nutrición y progreso").
- A static set of suggested questions per domain, filtered to domains with data, never
  to missing domains.
- Conversation with clear user/assistant turns.
- Answers cite the data range and sources used; estimates are labeled.
- Action cards for proposals that require confirmation.
- Empty, loading, error, and plan-gated states.

### Behavior

- Read-only answers are allowed within the member's own data.
- A proposed write appears as a supervised action card with **Revisar** and
  **Descartar**. Revisar opens the owning screen prefilled; the save there is the
  acceptance. Nothing is written before confirmation. In the MVP the assistant may
  propose logging a meal, creating a routine, or adjusting a nutrition target. It may
  not delete records, change privacy, change grants, or perform any other write.
- The assistant uses the same authorization layer as the app. It cannot query another
  member, a professional's data, or an ungranted scope.
- The assistant refuses medical interpretation, diagnosis, or treatment advice and says
  why.
- It states when data is missing instead of guessing; missing days are not zero.
- It never invents nutrients, weights, or sessions.
- Conversation history is kept for 90 days after the last message, then hard-deleted with
  its message content. Only an audit event that the conversation expired remains. The
  member can delete a conversation at any time, and deleting the account deletes all
  conversations.

### Plan gating

- Free members see a calm explanation of what the assistant does, what pro includes, and
  a link to Ajustes > Plan. The input is disabled, not hidden, and the rest of the app
  keeps working. There is no waitlist or request form in the MVP.
- Pro members and members with an active coach benefit get the full assistant.
- A coach benefit that lapses keeps access through the grace period, then the member sees
  the feature explanation and a Plan link. The grace countdown is never shown to the
  member.

### Degradation

- Provider outage or missing key: inline message, manual retry action, and a link to the
  underlying data. The app never blocks on AI.
- Exhausted provider quota: same state with a plain explanation.
- Malformed output: discard and explain; never show a partial write as successful.

### States

- No data yet: suggest creating a routine or logging a meal first.
- Plan-gated: feature explanation, what pro includes, and a link to Ajustes > Plan.
- Scope denied: explain that the request is outside the assistant's allowed data.
- Unavailable: inline degradation state, no modal.

## 3. Comunidad

### Structure

- Own profile summary: handle, display name, generated initials avatar, visibility chip,
  and a preview link.
- Friends list: opted-in friends, training streak, weekly consistency. No ranking.
- Requests: incoming and outgoing, accept, decline, cancel.
- Add friend: by handle or invite link. No email search, no directory.
- Public profile preview: exactly what a visitor sees.
- Privacy controls: profile, streak, weekly summary visibility; blocked members; report.
- Block and report from friend rows and public profiles.

### Rules

- Private by default. Nothing is public until the member opts in per field.
- Mutual friends only; no followers, no follower counts, no public metrics.
- Shareable fields are an allowlist: handle, display name, generated initials avatar, bio,
  training streak, and this week's completed session count. Never calories, macros, meals,
  weight, waist, measurements, imports, professional data, or assistant conversations.
- The public route is `noindex` and excluded from sitemaps.
- Handle is unique, normalized, and change-controlled: lowercase, 3–30 characters,
  letters, numbers, underscore, and hyphen only, must start with a letter, reserved names
  blocked, changeable at most once per 30 days. Old links resolve to a safe not-found.
- A block is created by one member and takes effect in both directions immediately; both
  profiles disappear from each other.
- Reports are rate-limited and audited, and email the operator on creation. Triage is
  manual and out-of-band; there is no admin console or admin role in the MVP.
- Deleting an account removes the public profile, requests, friendships, and blocks, and
  anonymizes reports involving that member.
- Comunidad is available on every plan. Every viewer sees the same allowlisted fields;
  plan tier never changes visibility. Neither the plan nor the viewer type exposes
  nutrition, weight, waist, measurements, imports, professional data, or assistant
  conversations.
- Notifications are in-app only, with one exception: professional invitations and
  security events also send email. There is no member-facing social email or digest in
  the MVP. A moderation report also emails the operator, which is an internal alert, not
  a member notification. The bell shows a single unread count; there are no per-type
  badges. Inside `/app/notificaciones`, events are grouped by type (professional,
  imports, assistant, social, security) and the member can mark all as read. In-app
  events are friend requests and acceptances, professional invitations and relationship
  changes, assignment or target proposals, assistant supervised actions awaiting
  confirmation, import completion or failure, and security events. Report outcomes are
  never sent to the reporter. Streak-pressure notifications are out.
- No feed, leaderboard, challenge, comment, or direct message.

### States

- Private profile: explain what is shared and what is not, with an enable action.
- No friends: invite link and a short explanation, no empty leaderboard.
- Request pending: show the direction and allow cancel.
- Blocked: neutral state, no reason exposed.
- Deleted or hidden profile: safe not-found page.

## 4. Ajustes

### Structure

- **Perfil** (`/app/ajustes/perfil`): display name, generated initials avatar, bio,
  handle, units (kg/lb display), timezone, locale (`es-ES`, read-only).
- **Preferencias** (`/app/ajustes/preferencias`): theme, notifications, reduced motion,
  and a read-only **Idioma** row showing "Español" with a short note that more languages
  are planned. There is no locale switcher in the MVP.
- **Seguridad** (`/app/ajustes/seguridad`): password, connected Google account, active
  sessions, sign out others.
- **Profesionales** (`/app/ajustes/profesionales`): active relationships, scopes,
  invitations, revoke.
- **Privacidad social** (`/app/ajustes/privacidad-social`): profile, streak, weekly
  summary visibility, blocked members, public profile preview.
- **Plan** (`/app/ajustes/plan`): current plan, entitlements, import allowance, AI
  availability, and a calm upgrade explanation. Plans are seeded demo data labeled "Plan
  de demostración — sin cobro", with no prices, checkout, or billing dates. When pro
  comes from a coach, show "Pro por tu coach" only on this screen, with no countdown; the
  grace state is professional-only.
- **Datos y privacidad** (`/app/ajustes/datos`): export, delete account, audit trail
  (`/app/ajustes/auditoria`), plain-language privacy summary, and the Open Food Facts
  attribution (ODbL).
- **Auditoría** (`/app/ajustes/auditoria`): read-only event list with date and type
  filters, pagination, and a link to the affected object where safe.

`/app/ajustes` is a grouped index and menu. Every section above is a subroute with its
own title, back action, and saved-state feedback; none is a long form on the index.

### Rules

- Export and deletion are always visible and always available, regardless of plan or
  professional relationship.
- Deleting an account explains the relationship revocation, file and assistant deletion,
  report anonymization, and the pseudonymized audit retention stance before confirmation.
- Professional grants can be changed or revoked here with immediate effect.
- Social visibility changes take effect immediately and invalidate cached previews.
- Theme preference is explicit; light is the default.
- Plan is read-only in the MVP. There is no checkout, invoice, or payment method, and the
  seeded plan shows entitlements only, never prices.
- Every destructive action is confirmed with consequences, never a single tap.

### States

- Saved: inline confirmation, no toast-only feedback for critical settings.
- Validation error: field-level, keeps the rest of the form intact.
- Session revoked: the user is signed out of other sessions and told why.
- Deletion pending: explain what is removed and when.

## Data rules

- **Import provenance** is preserved per record and survives edits and batch revert.
- **Allowances** are checked inside the transaction that creates a batch; concurrent
  uploads cannot exceed the cap.
- **Assistant authorization** resolves the actor and data scope on every tool call.
- **Assistant proposals** store proposed, accepted, and discarded states. Professional
  target proposals use proposed, accepted, rejected, or overridden.
- **Assistant history** is hard-deleted 90 days after the last message, keeping only an
  audit event that it expired. Member deletion is immediate. No message content survives
  either case.
- **Social visibility** is re-checked on every profile read and every cached projection;
  a block or downgrade invalidates immediately.
- **Public field allowlist** is enforced server-side, not by hiding UI.
- **Plan entitlements** are resolved server-side; JWT claims and client state are not
  authoritative.
- **Export coverage:** the export includes the member's own profile, friendships, friend
  requests, blocks, reports they filed, and assistant conversations as text plus the
  supervised action state. It excludes reports about the member, operator notes, provider
  ids, token counts, and cost metadata.
- **Audit events** cover imports, reverts, exports, deletion, assistant confirmations,
  visibility changes, blocks, reports, and plan changes.
- **Deletion** cascades across imports, assistant conversations, social graph, and
  private files.

## Mobile behavior

- All four surfaces are full-screen routes with a back action. The top bar keeps at most
  three trailing controls and never shows a text badge; status is a dot on the bell plus
  the owning card.
- **Importar**: upload, validation, batch status, and revert work on every device. Hevy,
  Strong, and MyFitnessPal batches complete on mobile through a one-decision-per-screen
  wizard. Generic CSV column mapping is desktop/tablet only and shows an explicit handoff
  state that keeps the batch saved.
- **Asistente**: input anchored above the keyboard; messages scroll independently;
  action cards stack vertically.
- **Comunidad**: friend rows with initials avatar, name, streak, and consistency; one decision per
  privacy row; block and report reachable from the row.
- **Ajustes**: grouped index, one decision per subroute, destructive actions in a
  confirmation sheet.

## Out of scope

- Real payment checkout, invoices, and billing management.
- Provider OAuth or automatic sync for imports.
- Public feed, leaderboard, challenge, comments, or direct messaging.
- Follower counts and public popularity metrics.
- Assistant-initiated writes without confirmation.
- Assistant medical advice or diagnosis.
- Admin backoffice or moderation console; reports are triaged out-of-band.
- Native share sheets that bypass the privacy allowlist.

## Decisions

Confirmed:

- Four global surfaces: Importar, Asistente, Comunidad, Ajustes. None is a tab.
- Importar is available on every plan with a free allowance; Asistente is pro.
- Free import allowance: 3 batches or 5,000 rows per calendar month, whichever comes
  first.
- Assistant conversations are kept for 90 days after the last message, then hard-deleted
  with their content; only an expiry audit event remains. The member can delete them at
  any time.
- The assistant may propose only three writes: log a meal, create a routine, adjust a
  nutrition target. Everything else is answer-only.
- Comunidad and Ajustes are available on every plan; plan tier never changes social
  visibility.
- Notifications are in-app only, plus email for professional invitations and security
  events.
- Export and deletion are never gated.
- Public profile is opt-in, mutual-friend based, and allowlisted; `noindex`.
- No feed, leaderboard, challenge, or messaging.
- No checkout in the MVP; plan status is read-only, plans are labeled as demo data, and no
  prices are shown.
- Export includes the member's own social graph, reports they filed, and assistant
  conversations; it excludes reports about the member, operator notes, and provider/cost
  metadata.

Resolved details:

1. **Assistant suggested questions:** Resolved: static per domain, filtered by
   available data.
2. **Supervised action editing:** Resolved: `Revisar` opens the owning screen prefilled;
   the save there is the acceptance.
3. **Handle policy:** Resolved: lowercase, 3–30 characters, letters/numbers/underscore/
   hyphen, must start with a letter, reserved names blocked, change at most once per 30
   days, old links resolve to a safe not-found.
4. **Ajustes density:** Resolved: route-per-section. `/app/ajustes` is a grouped index;
   Perfil, Preferencias, Seguridad, Profesionales, Privacidad social, Plan, Datos y
   privacidad, and Auditoría are subroutes.
5. **Moderation model:** Resolved: reports are audited and emailed to the operator, who
   triages them out-of-band; states are `open`, `actioned`, and `dismissed`; the reporter
   is not told the outcome.
6. **Report retention:** Resolved: a snapshot of the reported public profile, retained for
   12 months, then purged, and anonymized if either account is deleted.
7. **Abuse limits:** Resolved: 60 profile/handle requests per minute per IP, 10 friend
   requests per member per day and 3 per target per month, 5 reports per member per day
   with one open report per pair, and no block limit.
8. **Avatar policy:** Resolved: generated initials on a deterministic token color. No photo
   upload in the MVP.
9. **Public-profile gate:** Resolved: disabled by default and enabled by config flag only
   after blocking, reporting, the privacy matrix, the preview, `noindex`, deletion and
   export coverage, and rate limiting all work.
