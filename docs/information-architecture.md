# Information Architecture

Status: settled navigation skeleton. It resolves the gap between the feature epics,
`DESIGN.md`, and the reference screens. Detail lives in the per-surface documents; this
is not an implementation spec.

## Why this document exists

The discovery docs define what FitOS can do, but not how many tabs it has or what
lives inside each one. The Stitch references show only four member destinations
(Dashboard, Nutrition & AI, Importer, Privacy) and omit training and progress. The
MVP requires training, nutrition, progress, imports, AI, privacy, and settings, so
the shells must be defined explicitly before feature slicing.

## Navigation principles

- Four primary member destinations, maximum. Mobile bottom navigation cannot carry
  more without becoming a menu.
- A destination is a tab only if the member returns to it routinely. One-off or
  setup flows live in the top bar, profile menu, or a contextual entry point.
- Training and progress are separate primary tabs. Training is where the member
  acts; progress is where the member interprets.
- Import, assistant, community, and settings are global tools, not tabs. They are
  reachable from the top bar, the dashboard, and relevant empty states.
- Professionals get a different shell with their own destinations. They never see
  the member shell.
- Every screen has an empty state with one primary navigation action, a loading
  skeleton, and a safe error state.

## Member shell

### Primary tabs (4)

| # | Tab (UI) | Route | Job |
| --- | --- | --- | --- |
| 1 | **Hoy** | `/app/hoy` | What matters today, at a glance. |
| 2 | **Entreno** | `/app/entreno` | Plan routines and log sessions. |
| 3 | **Nutrición** | `/app/nutricion` | Log intake and manage targets. |
| 4 | **Progreso** | `/app/progreso` | Interpret body, training, and nutrition trends. |

### Global destinations (not tabs)

| Destination | Entry point | Route |
| --- | --- | --- |
| **Importar** | Top bar, Hoy data-status card, empty states | `/app/importar` |
| **Asistente** | Top bar, contextual "Preguntar" actions | `/app/asistente` |
| **Comunidad** | Hoy social card, avatar menu | `/app/comunidad` |
| **Ajustes y privacidad** | Avatar/profile menu | `/app/ajustes` |
| **Notificaciones** | Top bar bell | `/app/notificaciones` |

The mobile bottom bar shows only the four primary tabs. Import, assistant, community,
settings, and notifications are in the top bar or the avatar menu, as `DESIGN.md`
already states. A conditional “Revisión pendiente” badge appears in the top bar only
when an import needs review or failed.

### 1. Hoy

Purpose: a read-only daily briefing. It shows state and navigates; it does not log,
start, edit, or upload. Detailed content is defined in `docs/hoy-dashboard.md`.

Contents:

- Greeting, date, and one summary line computed from today's data.
- A training-streak badge for the member.
- Three domain tiles: **Entreno** (sessions/volume this week), **Nutrición**
  (calories and protein vs target, meals logged), **Progreso** (weight and trend).
  Each tile is a navigation shortcut, not an action.
- A 7-day consistency strip for training, nutrition, and weight.
- A today timeline of sessions, meals, measurements, imports, and professional
  proposals.
- A weekly pulse with training volume and calories vs target, plus a text summary.
- One to three rule-based highlights.
- Professional card only when a relationship is active: scopes, pending assignment
  or target proposal.
- Data status card only when there is a recent import, a failure, or pending review.
- A social card with friends' streaks and the member's privacy status, when enabled.
- A layout customization mode to show, hide, and reorder modules. The header and the
  three domain tiles stay fixed; modules 3–8 and 10 are customizable.

Empty state: a short explanation and a single Importar action below the fixed domain
tiles. No logging action.

### 2. Entreno

Purpose: act on training.

A member lands on a **Continuar sesión / Empezar rutina** card, a short week summary, and two segments. Detailed screens, rules, and resolved decisions are in `docs/entreno-tab.md`.

Segments:

- **Rutinas**: most recently performed routine first, then the rest, plus an archived
  link. Exercise count, last performed, start action.
- **Sesiones**: history list with date, duration, volume, source, and provenance.

Secondary screens:

- Routine detail and editor.
- Session logger (strength or cardio, sticky finish action, large targets).
- Session detail with sets, notes, source, and provenance.
- Exercise library and custom exercise creation.
- Week summary **Editar objetivo** sheet for the weekly session target.

Exercise-level progression is not duplicated here. It lives in Progreso with the
training domain selected.

Empty state: "No hay rutinas" with "Crear rutina" and "Importar historial".

### 3. Nutrición

Purpose: log intake and understand today's targets.

The selected day is the entry point. The daily summary stays visible; meal sections
use the member's own labels, defaulting to Desayuno, Comida, Cena, and Snacks. Detailed
screens, rules, and resolved decisions are in `docs/nutricion-tab.md`.

Segments inside the tab:

- **Día** (default): energy and macro summary, meals for the selected date, date
  switcher.
- **Recetas**: recipe list and detail.
- **Objetivo**: active target, source (self-set or professional-proposed), history.

Secondary screens:

- Food search (Open Food Facts and manual foods), camera barcode scan, recent foods.
- Food detail with source, basis quantity, and nutrients.
- Recipe editor with ingredients, servings, and per-serving macros.
- Add-food flow with quantity, unit, and meal.
- Quick entry for kcal and macros without a food or recipe.
- Meal label manager: rename, reorder, add, remove.
- Target detail with accept/override/reject when professional-proposed.

Estimates and low-confidence values are visibly marked. Provenance is shown on
imported foods.

Empty state: "Aún no hay comidas" with "Buscar alimento", "Crear receta", and
"Importar nutrición".

### 4. Progreso

Purpose: interpret trends across domains.

Three segments: Cuerpo, Entreno, and Nutrición. Detailed modules, chart rules, and
resolved decisions are in `docs/progreso-tab.md`.

Segments inside the tab:

- **Cuerpo**: weight and optional waist, trend, measurement history.
- **Entreno**: weekly volume, session frequency, exercise selector and progression.
- **Nutrición**: calorie and macro adherence, weekly intake, target comparison.

Shared controls: date range (7/30/90 days, adaptive to available history), chart plus
accessible table alternative, and a text summary. The only write is adding, editing, or
deleting a body measurement.

Empty state: "Aún no hay progreso" with "Registrar peso" and "Ver entrenos".

## Member global screens

Importar, Asistente, Comunidad, and Ajustes are detailed in
`docs/member-global-surfaces.md`. They are full-screen routes outside the tab bar.

### Importar

- Source/status summary and supported formats.
- Upload with type and size validation.
- Recent batches: source, status, counts, date.
- Review: column mapping, duplicates, low-confidence records, validation errors.
- Confirmation summary and revert with consequences explained.
- Batch detail with per-record provenance.

### Asistente

Available with a pro member plan or through an active coach benefit. Free members see
a feature explanation and a link to Ajustes > Plan instead of a broken screen.

- Conversation with a scope statement and suggested questions.
- Answer with date range and source summary.
- Supervised action cards with **Revisar** and **Descartar**. Revisar opens the owning
  screen prefilled; the save there is the acceptance. The assistant may propose only
  logging a meal, creating a routine, or adjusting a nutrition target.
- Conversation history is kept for 90 days after the last message, then hard-deleted with
  its content; the member can delete it at any time.
- Denied state when a request exceeds available data or capability.
- Clear degradation state when AI is unavailable; the rest of the app keeps working.

### Comunidad

- Friend list with current streaks and weekly consistency, only for opted-in friends.
- Friend requests: send by handle or invite link, accept, decline, remove.
- Own public profile preview: exactly what others see.
- Privacy controls: profile, streak, and weekly summary visibility; private by
  default; block and report.
- No direct messaging, public feed, leaderboard, or challenge in the MVP.
- Every viewer sees the same allowlist: training streak and this week's completed
  session count. Plan tier never changes visibility; privacy settings always decide
  what is shared.

### Ajustes y privacidad

Sections:

`/app/ajustes` is the index for Perfil and Preferencias. Seguridad, Profesionales,
Privacidad social, Plan, Privacidad y datos, and Auditoría are subroutes.

- **Perfil**: display name, generated initials avatar, bio, handle, units (kg/lb display),
  timezone, locale (`es-ES`, read-only).
- **Preferencias**: theme, notifications, reduced motion, and a read-only **Idioma** row
  showing "Español" with a short note that more languages are planned. No locale
  switcher in the MVP.
- **Seguridad**: password, connected accounts, active sessions.
- **Profesionales**: relationships, scopes, invitations, revoke.
- **Privacidad social**: profile visibility, streak visibility, weekly summary
  visibility, blocked members, public profile preview.
- **Privacidad y datos**: export, delete account, audit trail entry point, plain-
  language privacy summary with verifiable claims, and the Open Food Facts attribution
  (ODbL).
- **Auditoría**: read-only event list with date/type filters, pagination, and a link to
  the affected object where safe.
- **Plan**: current plan, entitlement summary, import allowance, AI availability, and
  the upgrade explanation. No checkout in the MVP.

## Professional shell

The professional shell has three tabs and a secondary template destination. It requires
an active coach plan; a member linked to the coach inherits pro member entitlements.
Detailed screens, flows, and resolved decisions are in `docs/professional-tabs.md`.

### Primary tabs (3)

| # | Tab (UI) | Route | Job |
| --- | --- | --- | --- |
| 1 | **Clientes** | `/pro/clientes` | Find a linked member and open their scope-limited detail. |
| 2 | **Invitaciones** | `/pro/invitaciones` | Accept, decline, or review pending invitations. |
| 3 | **Perfil** | `/pro/perfil` | Bio, professional specialty, plan, account. |

Invitations may also arrive by email; the tab is the durable place to see pending
and past invitations.

### Client detail

Internal tabs, shown only when the corresponding scope is granted:

- **Resumen**: relationship status, scopes, recent activity available in scope.
- **Entreno**: routines and sessions, read-only.
- **Nutrición**: intake and targets, read-only.
- **Progreso**: body and trend summaries covered by `progress`.

Actions:

- Trainer: assign a routine snapshot within `training`.
- Nutritionist: propose daily targets within `nutrition`.
- Neither role edits member logs or exports member data.

When a grant is revoked, the next request re-checks access, the UI refetches, and
the tab or action disappears. No stale cache is trusted for a new action.

### Secondary screens

- **Plantillas** (`/pro/plantillas`): a trainer's routine templates and editor. Not a
  primary tab; reachable from the assign flow and Perfil.
- Routine assignment flow: pick template, preview, note, confirm.
- Nutrition target proposal flow: values, preview, note, confirm.
- Relationship end confirmation.

## Authentication and onboarding (no tabs)

- Sign in, register, verify email, forgot/reset password.
- Onboarding: display name, units (kg/lb display), timezone, theme, and an optional first
  action (create routine, log meal, import history). Locale is set to `es-ES`
  automatically and shown read-only in Ajustes > Perfil; onboarding does not ask for a
  language.
- Invitation acceptance: sign in or register with the invited email, then accept or
  decline.

## Mobile behavior

The four-tab skeleton is the right shape for mobile: four destinations fit a
390 px bottom bar with icon plus a short label, and the four daily jobs (today,
train, eat, progress) map to thumb-reachable destinations. The global screens are
occasional, so they should not consume a tab slot. The problems are not the tab
count; they are the screens that were designed as desktop tables or long forms.

### Shell

- Bottom bar: four items, icon plus 11–12 px label, 44 px minimum target, safe-area
  padding. Labels are **Hoy · Entreno · Nutrición · Progreso**. Do not use the
  longer Stitch label "Nutrición & IA".
- Top bar: page title on the left, at most one contextual action, notifications, and
  avatar menu on the right. A conditional “Revisión pendiente” badge appears only when
  an import needs review or failed. Do not put import, assistant, notifications, and
  settings all in the bar; it will not fit at 390 px.
- Put **Asistente** behind one top-bar icon and contextual "Preguntar" actions.
  Put **Importar** behind the Hoy data-status card, empty states, and the avatar
  menu.
  Settings stay in the avatar menu.
- Hide the bottom bar while the software keyboard is open during logging, or keep
  inputs above it with `dvh` and `visualViewport` handling.
- Use full-screen routes with a back action for Asistente and Importar on mobile.
  A floating panel over the bottom bar competes with navigation and the keyboard.

### Hoy on mobile

- Priority order: header, three compact domain rows, then the week strip.
- The three domain tiles become compact stacked rows, not a carousel; no domain may
  be hidden behind a swipe.
- Replace the main chart with the week strip and two small weekly charts. Hoy is a
  briefing, not a second analytics screen.
- No quick actions or bottom sheets for logging. Cards only navigate.
- Above the fold: header, three domain rows, and the start of the week strip.

### Entreno on mobile

- Routine cards and history lists are naturally mobile-friendly.
- The session logger is the hardest screen: one set per card row, numeric keypads,
  large steppers, no horizontal table, sticky finish action above the bottom bar.
  There is no rest timer in the MVP.
- Exercise selection uses a searchable full-screen list, not a nested dropdown.
- Do not hide the finish action behind the keyboard or a scroll position.

### Nutrición on mobile

- Date switcher plus macro summary at the top, meals below.
- Food search is a full-screen route, not a modal inside a modal.
- Quantity and unit entry use a bottom sheet with a numeric keypad and recent foods.
  There is no favorites flag in the MVP.
- Recipe editor is the second-hardest screen. Use a step flow (ingredients, servings,
  review) rather than a dense desktop form; keep advanced editing for tablet/desktop
  if needed.
- Target accept/override/reject is a simple confirmation sheet.

### Progreso on mobile

- One chart at a time, one highlighted series, fewer ticks, and a text summary.
- Range selector as a segmented control; domain selector as tabs or a select.
- Replace data tables with stacked definition rows. Offer the full table behind an
  expandable "Ver datos" section.
- Never require horizontal scrolling for primary content.

### Importar on mobile

This is the weakest fit. Upload and batch status are fine, but column mapping,
duplicate review, and per-record correction are desktop-shaped tasks.

Recommended mobile scope:

- Upload a file, see validation, and follow batch status.
- Review a simple batch with no mapping conflicts and confirm it.
- Send complex batches to a "revisar en escritorio" state with a clear explanation.

If full import review must work on mobile, it needs a one-decision-per-screen wizard,
not a table. Decide this explicitly; do not assume the desktop review screen will
compress.

### Asistente on mobile

- Full-screen conversation with a back action, scope statement, and suggested
  questions.
- Input anchored above the keyboard; messages scroll independently.
- Supervised action cards stack vertically with **Revisar** and **Descartar** buttons.
- Degraded state is an inline message, not a blocking modal.

### Comunidad on mobile

- Full-screen route with a back action, not a primary tab.
- Friend list as compact rows: avatar, name, streak, weekly consistency. No
  leaderboard sorting by default.
- Public profile preview uses the same layout as the public page, with clear
  "Privado / Amigos / Público" chips.
- Privacy controls are one decision per row, with plain-language explanations.
- Block and report are available from the friend row and the public profile.
- No direct messaging, feed, or challenge screens.

### Professional workspace on mobile

- Clientes and read-only client summaries work well as a list plus drill-down.
- Client detail has four internal tabs; use scrollable tabs or a select, and show
  only granted scopes.
- Routine assignment and target proposal are long forms. Make the common path
  mobile-usable (pick routine, preview, confirm; enter target values, preview,
  confirm) and keep advanced editing for larger screens.
- Trainers often work from a phone in the gym, so routine assignment should not be
  desktop-only. Nutrition target proposals are simpler and should be mobile-first.

### Auth and onboarding

- One decision per step, large inputs, correct `inputmode` and `autocomplete`.
- Do not require a long profile form before the first useful action.

## Mobile acceptance checks

- 390×844 with keyboard open: no input or primary action hidden.
- Bottom bar never overlaps content, sticky actions, or safe areas.
- All primary flows work with one hand and 44 px targets.
- No horizontal scrolling for primary content.
- Charts have a text summary and an accessible data alternative.
- Session logging, food logging, and target confirmation complete without a
  desktop-only step.
- Import review has an explicit mobile scope, not an untested compressed table.

## Route map

```text
/                         landing or redirect
/auth/sign-in
/auth/sign-up
/auth/verify
/auth/reset

/onboarding

/app/hoy
/app/entreno
/app/entreno/rutinas/nueva
/app/entreno/rutinas/[id]
/app/entreno/rutinas/[id]/editar
/app/entreno/sesiones/nueva
/app/entreno/sesiones/[id]
/app/entreno/ejercicios
/app/nutricion
/app/nutricion/alimentos
/app/nutricion/recetas
/app/nutricion/recetas/nueva
/app/nutricion/recetas/[id]
/app/nutricion/recetas/[id]/editar
/app/nutricion/objetivo
/app/progreso
/app/importar
/app/importar/lotes/[id]
/app/asistente
/app/comunidad
/app/comunidad/amigos
/app/comunidad/perfil
/app/notificaciones
/app/ajustes
/app/ajustes/seguridad
/app/ajustes/profesionales
/app/ajustes/privacidad
/app/ajustes/privacidad-social
/app/ajustes/plan
/app/ajustes/auditoria

/u/[handle]

/pro/clientes
/pro/clientes/[id]
/pro/invitaciones
/pro/perfil
/pro/plantillas
/pro/plantillas/[id]
```

## Screen count

- Member primary tabs: **4**.
- Professional primary tabs: **3**.
- Member global surfaces: **4** (Importar, Asistente, Comunidad, Ajustes), plus a
  notification center at `/app/notificaciones`.
- Public routes: **1** (`/u/[handle]`).
- Auth/onboarding: **4–5** screens.
- Contextual feature screens: routine editor, session logger, food search, recipe
  editor, import review, batch detail, client detail, routine templates,
  assignment/proposal forms, friend requests, public profile preview, privacy settings.

This is intentionally not a screen-count target. Features are sliced by behavior;
the IA only fixes where behavior lives.

## Decisions

Resolved:

- Four member tabs. Comunidad, Import, Assistant, Settings, and the notification center
  stay outside the tab bar.
- Four tabs: Hoy, Entreno, Nutrición, Progreso.
- Comunidad is a global surface, not a fifth tab, for the MVP.
- Streak: weekly training consistency is the only streak in the MVP; nutrition and
  progress streaks are out.
- Friend model: mutual friends, no followers.
- Public profile defaults: private; sharing is opt-in per field.
- The social layer is in the MVP. It adds a public route, a friend graph, a privacy
  matrix, and moderation basics.
- Plans: seeded `member_free`, `member_pro`, `pro_coach`; AI is the defining pro
  feature, imports are capped not gated, Comunidad is not gated, and real billing is
  post-MVP.
- Notifications are in-app, plus email for professional invitations and security events.

Resolved details:

1. The final coach active-client cap: resolved at 20 active clients, with a Finalizados
   filter.
2. Badge count semantics: resolved. The bell shows one unread count, and the notification
   center groups events by type. There are no per-type badges.
3. Professional sign-up: resolved as invitation-first. An independent professional
   account is post-MVP.

Resolved elsewhere: the free import allowance resets per calendar month in the member's
profile timezone and counts a batch when it is confirmed; see
`docs/member-global-surfaces.md`.
