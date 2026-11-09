# Professional Shell: Tabs and Content Model

Status: settled for implementation. This defines the professional side of FitOS: **Clientes**,
**Plantillas**, **Invitaciones**, **Perfil**, and the secondary screens they depend on. It
follows the same method as the member tab docs.

## Purpose and constraint

The professional shell lets an invited trainer or nutritionist see the member data they
were explicitly granted and act only where the scope allows.

- Find a linked member and open their scope-limited detail.
- Accept or decline invitations.
- Assign a routine snapshot as a trainer.
- Propose a daily nutrition target as a nutritionist.
- Manage their own profile and account.

Hard constraints:

- A professional never owns member data. There is no export, bulk download, or edit of
  member logs.
- Every client screen is filtered by the active relationship and the specific grant.
- No professional discovery, marketplace, reviews, or public directory.
- No chat, comments, or real-time messaging. Assignment and proposal notes are one-way.
- No scheduling, compliance scores, or automated coaching workflows.
- No payment flow in the MVP. Plans and entitlements are seeded; real billing is
  post-MVP. See "Commercial layer".
- The member controls scopes and can revoke at any time. Revocation is immediate.
- The professional shell uses the same visual system as the member app, not a separate
  clinical skin.

## Jobs

1. "Which members am I working with, and what changed since I last looked?"
2. "Open a member and see only what I am allowed to see."
3. "Assign my routine to this member."
4. "Propose a daily target to this member."
5. "Accept or decline an invitation."
6. "Keep my professional profile and account details current."
7. "See that a grant was revoked without retaining a stale copy of the data."

## Cross-app patterns

| App | Relevant pattern | Take | Avoid |
| --- | --- | --- | --- |
| Trainerize | Client list, assigned workouts, client logging, check-ins. | Client list with scope chips and a clear assign flow. | Chat, habit coaching, payments, branded apps. |
| TrueCoach | Coach dashboard, program assignment, client history. | Assignment preview and member-owned snapshot. | Messaging threads, compliance scoring, video library. |
| TrainingPeaks Coach | Athlete list, planned vs completed, comments. | Read-only completed data and planned target context. | TSS/CTL, calendar periodization, athlete export. |
| Everfit / PT Distinction | Coaching CRM, check-ins, habit tracking. | Simple client overview. | CRM, leads, payments, marketing automation. |
| Hevy Coach | Coach view of routines and workouts. | Reuse of coach routines as templates. | Social feed and community features. |

Filter: if a pattern requires chat, payments, scheduling, or ownership of the member's
data, it is not in the MVP.

## Shell

### Primary tabs (4)

| # | Tab | Route | Job |
| --- | --- | --- | --- |
| 1 | **Clientes** | `/pro/clientes` | Find a linked member and open their scope-limited detail. |
| 2 | **Plantillas** | `/pro/plantillas` | Build and reuse routine templates. Trainers only. |
| 3 | **Invitaciones** | `/pro/invitaciones` | Accept, decline, or review pending and past invitations. |
| 4 | **Perfil** | `/pro/perfil` | Specialty, bio, account, and preferences. |

Plantillas is a primary destination because a trainer returns to it whenever they assign
a routine; it is not a setup screen and must not be demoted to a menu entry. Nutritionists
do not have templates, so they see three tabs: Clientes, Invitaciones, Perfil.
Invitaciones keeps a tab and a pending badge because invitations arrive asynchronously.

The professional never sees the member shell. A dual-role person uses two accounts in
the MVP, as defined in `docs/user-and-access-model.md`.

### Secondary screens

- Client detail with internal tabs limited by grants.
- Routine template editor (`/pro/plantillas/[id]`).
- Routine assignment flow.
- Nutrition target proposal flow.
- Relationship end confirmation.

## 1. Clientes

### List

- Default: active relationships only.
- Filters: **Activos** and **Finalizados**. Finalized relationships show name and end
  date but no health data.
- Search by member display name. No email search, no directory.
- Sort: most recent activity in a granted scope first, then name.
- Row: initials avatar, member name, scope chips (`training`, `nutrition`,
  `progress`), last activity date within the granted scopes, and a badge when an
  assignment or proposal is pending or was recently accepted/rejected.
- On desktop the rows form a compact table with a detail panel; on mobile they become
  stacked rows. It must stay scannable at the 20-client cap.
- No adherence score, no ranking, no risk flag, no revenue or package fields.

### Client detail

Header: member name, relationship since, current scopes, and an overflow action to end
the relationship. No email, phone, address, or social profile.

Internal tabs, rendered only when the corresponding scope is granted:

| Tab | Scope | Content | Action |
| --- | --- | --- | --- |
| **Resumen** | any active grant | Relationship status, scopes, recent activity available in scope, pending items | None |
| **Entreno** | `training` | Routines, recent sessions, volume summary, assigned-routine status | Assign routine |
| **Nutrición** | `nutrition` | Recent days, intake summary, active target, proposal status | Propose target |
| **Progreso** | `progress` | Weight and waist trend, plus training/nutrition summaries only if those scopes are also granted | None |

Rules:

- If a scope is missing, its tab does not exist in the DOM, not merely hidden by CSS.
- The default tab is **Resumen**. A deep link to an ungranted tab returns a safe
  not-found state.
- The professional cannot edit a session, meal, measurement, routine copy, or target.
- The professional cannot export or download member data.
- Ending the relationship asks for confirmation, explains the immediate loss of
  access, and does not delete the member's data.
- After revocation, the next request is denied, the tab disappears, and the client
  list no longer shows health data.

### Empty states

- No active clients: explain that a member must invite them, and point to
  Invitaciones. No "find members" action.
- No pending items: a calm "Sin acciones pendientes".
- Finalized filter with no rows: "Aún no hay relaciones finalizadas".

## 2. Plantillas and routine assignment (trainer)

Trainers need their own templates before they can assign anything. **Plantillas** is a
primary tab for trainers at `/pro/plantillas`; it is reachable in one tap and from the
assign flow. It is not a secondary screen.

### Template list and editor

- List: template name, exercise count, last updated, times assigned.
- Editor: same structure as the member routine editor — ordered exercises, target sets
  and reps, optional notes. No member data is involved.
- Templates belong to the professional, not to a member.
- Archive and duplicate are allowed. Deleting a template never affects an already
  assigned snapshot.

### Assign flow

1. Open a client with `training`.
2. Choose **Asignar rutina**.
3. Pick one of the professional's templates.
4. Preview the exercises and targets, add an optional one-way note, and confirm.
5. The routine is copied into the member's account as a member-owned snapshot.
6. The member sees it in Entreno with trainer name, assignment date, and provenance.
7. The professional sees the assignment status; a later assignment supersedes the
   previous one without rewriting historical sessions.

Rules:

- The member can edit or archive their copy. The professional's template is unchanged.
- The professional cannot force a routine, edit the member's copy, or see session notes
  outside the granted training scope.
- The assignment note is visible to the member and is not a conversation.

## 3. Nutrition target proposal (nutritionist)

1. Open a client with `nutrition`.
2. Choose **Proponer objetivo**.
3. Enter kcal, protein, carbs, fat, optional fiber, and an optional one-way note.
4. Preview and confirm.
5. The member receives a proposal and can accept, override, or reject it.
6. The professional sees the proposal status but cannot activate a target directly.

Rules:

- The active target is always member-owned.
- A rejected or superseded proposal remains in history.
- Only one pending proposal per member at a time, to avoid pressure and notification
  spam.
- No meal plans, menus, grocery lists, or diet generation in the MVP.
- No calories-burned or exercise-compensation advice.

## 4. Invitaciones

- Default: pending invitations at the top, then history.
- Row: member display name, requested scopes, invited date, expiry date, status.
- Actions: **Aceptar** and **Rechazar**.
- Accepted: relationship becomes active and the member appears in Clientes.
- Declined, expired, and revoked invitations are read-only.
- The invitation is bound to the invited email. A different verified email requires an
  explicit account link.
- A professional cannot invite a member, search for members, or browse profiles.
- Expiry is 7 days by default; an expired invitation requires the member to reissue it.
- Accepting an invitation creates the relationship; grants come from the member's
  requested scopes and are re-checked on every request.
- No email body with health data. The invitation email contains the member's display
  name, the professional's name, and a link.

### States

- No pending invitations and no history: explain that a member must invite them; no
  search or directory action.
- Loading: skeleton rows that match the invitation list.
- Error: keep the list and offer retry.
- Expired, declined, or revoked: read-only rows with status and date; no accept action.
- Coach plan inactive: explain the plan requirement and disable acceptance instead of
  accepting and then failing.

## 5. Perfil

- **Perfil**: display name, bio, professional specialty, account, locale (`es-ES`,
  read-only), theme, and plan status with active-client usage. No checkout in the MVP.
- Account email, password, connected Google account, and active sessions.
- Invitation email notifications on or off.
- Professional profile is visible only to linked members; there is no public page,
  directory, rating, or review.
- No credential verification in the MVP. Do not show a "verified" badge or make
  clinical claims in the bio.
- Invitation acceptance is blocked when the coach plan is not active; the screen explains
  the plan requirement instead of accepting and then failing.
- Ending a relationship is done per client, not from the profile.

### States

- Saved: inline confirmation.
- Validation error: field-level, keeps the rest of the form intact.
- Plan inactive or in grace: show the plan state, the grace end date, and a calm
  explanation. The professional sees the grace banner in Perfil and a compact banner in
  Clientes; the member sees "Pro por tu coach" in Ajustes > Plan without a countdown.
- Session revoked: signed out of other sessions and told why.

## Data and access rules

- The backend resolves the actor, relationship, and scope on every request. A valid JWT
  is not enough.
- The client list is built from active relationships only. The finalized filter exposes
  names and dates, never health data.
- Every client query filters by member id and granted scope. No full-member serializers.
- Assignment and proposal endpoints require both an active relationship and the
  relevant scope; read access alone is not enough.
- Professional reads, assignments, proposals, acceptances, and relationship endings
  create audit events.
- A professional cannot see another professional's relationships, notes, or activity.
- A professional who is also a friend of the member does not get health data through
  the social surface; the professional and social views stay separate.
- The professional cannot export, bulk-download, or print member data.
- Deleted member account: relationship is revoked first; the professional sees an ended
  relationship with no data.

## Mobile behavior

- Four tabs fit the bottom bar for trainers: Clientes, Plantillas, Invitaciones, Perfil.
  Nutritionists see three.
- Clientes uses stacked rows with a detail panel, not a horizontally scrolling table.
- Client detail uses scrollable internal tabs, showing only granted scopes.
- Plantillas is mobile-first and reachable in one tap; assignment is pick template,
  preview, confirm.
- Target proposal: a short form with a numeric keypad and a preview step.
- Invitations: one-decision rows with accept/decline and a pending badge on the tab.
- Perfil: standard form; keep advanced account actions behind a secondary screen.
- End-relationship confirmation is a destructive confirmation sheet.

## Out of scope

- Chat, comments, threads, video calls, and push messaging.
- Professional discovery, marketplace, ratings, reviews, and public profiles.
- Payments, subscriptions, packages, and billing as implemented flows. Plan state is
  seeded for the demo; there is no checkout, invoice, or payment provider in the MVP.
- Scheduling, session booking, and calendars.
- Client export, bulk download, and printing.
- Editing member logs, routines, measurements, or targets.
- Compliance scores, adherence grades, and risk flags.
- Custom branding, white-label apps, and client mobile apps.
- AI coaching, automatic program generation, and auto-progression.
- Meal plans, menus, and grocery lists.
- Professional-created member accounts.

## Commercial layer

The business model is part of the product, but real billing is not in the MVP build.

### Plans

| Plan | Who | MVP behavior |
| --- | --- | --- |
| **Free member** | Default member account | Core logging, Progreso, Comunidad, export, and account management. Imports are available within the free allowance (no AI assistant). |
| **Pro member** | Member with a pro subscription or an active coach benefit (seeded in the MVP) | Everything in free, no monthly import cap, and the AI assistant (including AI recipe extraction). |
| **Pro coach** | Trainer or nutritionist with an active pro coach subscription (seeded in the MVP) | The professional shell, invitations, routine assignment, target proposals, and up to the plan's active-client cap. |

### Entitlements

- **AI assistant is the defining pro feature.** It is unavailable on the free plan.
- **Imports are not gated.** Every member can import; the free plan allows 3 batches or
  5,000 rows per calendar month, whichever comes first, and pro has no monthly cap.
- **Comunidad is not gated.** Every member gets friends, the public profile, and privacy
  controls. Every viewer sees the same allowlist; plan tier never changes visibility.
  The member's privacy settings still decide what is shared at all.
- **Core logging is never gated.** Hoy, Entreno, Nutrición, Progreso, body
  measurements, and exports stay available on the free plan.
- **Export and account deletion are never gated.** Subscription state never blocks data
  portability.

### Coach benefit

- A professional coach needs an account and an active coach plan before accepting
  invitations or managing clients.
- A member linked to an active coach inherits **pro member** entitlements through that
  coach, without paying separately.
- The coach plan is a single seeded plan with an **active-client cap of 20**; it is not a
  pricing statement. It includes the professional shell.
- When the coach plan lapses, client pro access continues through a **14-day grace
  period**. After that, the coach benefit ends: clients revert to the free plan, keep
  all of their data, and keep the relationship and scopes. The professional loses the
  ability to accept new invitations and to perform new assignments or proposals until
  the plan is active again. The grace banner is shown to the professional in Perfil and
  as a compact banner in Clientes; the member sees "Pro por tu coach" in Ajustes > Plan
  without a dashboard countdown.
- Read access already granted remains a member-controlled grant; the plan never
  silently revokes a member's relationships.

### MVP staging

- Model `plan`, `subscription`, and `entitlement` as data and enforce them server-side.
- Seed a demo Pro member and a demo Pro coach; no card form, no payment provider, no
  webhook, no invoice.
- Show plan status and entitlements in Ajustes (member) and Perfil (professional).
- Post-MVP: add a payment provider, webhooks, invoices, proration, dunning, and tax
  handling.
- Do not fake a checkout in the demo and call it billing.

## Decisions

Confirmed:

- Four professional tabs for trainers: Clientes, Plantillas, Invitaciones, Perfil.
  Nutritionists see three: Clientes, Invitaciones, Perfil.
- Plantillas is a primary tab, not a secondary destination. It is where trainers start
  an assignment.
- Invitaciones stays a tab with a pending badge; it no longer displaces Plantillas.
- Scopes: `training`, `nutrition`, `progress`; tabs only for granted scopes.
- Read-only member data; assignment and proposal are the only writes.
- Assignment creates a member-owned snapshot; target proposals are member-approved.
- Credentials are omitted; no verified badge and no clinical claims.
- No chat, export, marketplace, or public directory.
- A professional needs an account and an active coach plan to accept invitations and
  manage clients. The account is created through a member invitation; independent
  professional sign-up is post-MVP.
- The coach plan is a single seeded plan with an active-client cap of 20; it is not a
  pricing statement.
- A linked member inherits pro member entitlements while the coach plan is active or in
  its grace period.
- Plan gating is display and entitlement only: the AI assistant is the defining pro
  feature, imports are capped not gated (free: 3 batches or 5,000 rows per calendar
  month), and Comunidad is not gated.
- Client pro access survives a 14-day grace period after the coach plan lapses, then
  ends; data, relationships, and scopes are kept.
- The MVP seeds plans and entitlements; real billing is post-MVP.

Resolved details:

1. **Client cap value:** Resolved: 20 active clients for the MVP.
2. **Professional sign-up:** Resolved: invitation-first only. An independent professional
   account is post-MVP.
3. **Client list default:** Resolved: active only, with a Finalizados filter.
4. **Assignment note:** Resolved: include an optional one-way note.
5. **Pending proposal limit:** Resolved: one pending target proposal per member.
6. **Ending relationships:** Resolved: both sides can end; write the professional-side UI
   copy during implementation.
