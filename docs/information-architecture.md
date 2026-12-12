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
- A destination appears only when it has behavior. Propose 01 ships three: Hoy, Entreno
  and Progreso. Nutrición joins the bar, sidebar and rail with propose 10; no disabled or
  empty placeholder destination ships before then.
- A destination is a tab only if the member returns to it routinely. One-off or
  setup flows live in the top bar, profile menu, or a contextual entry point.
- Global tools never take a tab. Import, assistant, community, settings, and
  notifications have one canonical entry per viewport (below), plus optional
  discovery entries on Hoy, empty states, and contextual actions.
- Training and progress are separate primary tabs. Training is where the member
  acts; progress is where the member interprets.
- Professionals get a different shell with their own destinations. They never see
  the member shell.
- One segmented control per screen. It switches a view inside a tab; a date, range,
  or filter is a button or sheet, never a second row of pills.
- Every screen has an empty state with one primary action and optional secondary
  links, a loading skeleton, and a safe error state.
- Navigation state is part of the contract: each tab keeps its own stack and scroll,
  and in-tab state is URL-addressable.

## Member shell

### Primary tabs (4)

| # | Tab (UI) | Route | Job |
| --- | --- | --- | --- |
| 1 | **Hoy** | `/app/hoy` | What matters today, at a glance. |
| 2 | **Entreno** | `/app/entreno` | Plan routines and log sessions. |
| 3 | **Nutrición** | `/app/nutricion` | Log intake and manage targets. |
| 4 | **Progreso** | `/app/progreso` | Interpret body, training, and nutrition trends. |

### Global surfaces (not tabs)

| Destination | Canonical entry | Route |
| --- | --- | --- |
| **Importar** | Desktop sidebar > Herramientas; tablet top-bar overflow; mobile avatar menu > Herramientas; Hoy data-status card; empty states; import review notification | `/app/importar` |
| **Asistente** | Desktop sidebar > Herramientas; tablet top-bar overflow; mobile avatar menu > Herramientas (top-bar icon is a pro shortcut); contextual "Preguntar" actions | `/app/asistente` |
| **Comunidad** | Desktop sidebar > Herramientas; tablet top-bar overflow; mobile avatar menu > Herramientas; Hoy social card | `/app/comunidad` |
| **Ajustes y privacidad** | Account row in the desktop/tablet shell; avatar menu on mobile | `/app/ajustes` |
| **Notificaciones** | Top-bar bell on every viewport | `/app/notificaciones` |

The mobile bottom bar shows only the four primary tabs. The rest are reached through
the canonical entries above; discovery entries on Hoy and in empty states are allowed
as long as they do not become a second navigation system.

### Shell by viewport

- **Desktop (≥ 1024 px):** fixed 256 px sidebar with the four primary destinations, a
  **Herramientas** group (Importar, Asistente, Comunidad), and the account row at the
  bottom. The top bar holds the notification bell. This is the one viewport where the
  global tools are always visible; do not hide them behind Hoy.
- **Tablet (768–1023 px and at least 600 px tall):** 72–80 px icon rail with the four
  primary destinations and the account row. A **Herramientas** overflow and the
  notification bell sit in the top bar. No drawer in the MVP; one mechanism, not two.
- **Mobile (< 768 px or shorter than 600 px):** bottom bar with the four destinations.
  The top bar holds back or page title, the assistant icon for pro members, the bell,
  and the avatar. Importar, Asistente, and Comunidad live in the avatar menu under
  **Herramientas**; the top-bar assistant icon is a shortcut, not the only entry, so a
  free member can still open the Assistant explanation.
- **Short landscape (height < 600 px):** uses the mobile shell even when the width is
  768 px or more. Width alone does not select the tablet shell.

The top bar carries at most **three trailing controls** at 44 px each. The page title
truncates before any control is dropped, and contextual actions live in page content,
not in the global bar. An import that needs review is a dot on the bell plus the Hoy
data-status card, never a text badge in the top bar.

### 1. Hoy

Purpose: a read-only daily briefing. It shows state and navigates; it does not log,
start, edit, or upload. Detailed content is defined in `docs/hoy-dashboard.md`.

Contents:

- Greeting, date, and one summary line computed from today's data.
- A training-streak badge for the member.
- Three domain tiles: **Entreno** (weekly target ring, sessions and volume this week,
  streak badge), **Nutrición** (today's kcal against the target with remaining kcal and
  macro meters), **Progreso** (latest weight, 14-day change, trend sparkline, and the
  distance to the weight goal when there is one). Each tile is a navigation shortcut,
  not an action.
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

Two segments: Cuerpo and Entreno. Detailed modules, chart rules, and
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

`/app/ajustes` is a grouped index and a menu, not a form. Every section below is a
subroute with its own title, back action, and saved-state feedback.

- **Perfil** (`/app/ajustes/perfil`): display name, generated initials avatar, bio,
  handle, units (kg/lb display), timezone, locale (`es-ES`, read-only).
- **Preferencias** (`/app/ajustes/preferencias`): theme, notifications, reduced motion,
  and a read-only **Idioma** row showing "Español" with a short note that more languages
  are planned. No locale switcher in the MVP.
- **Seguridad** (`/app/ajustes/seguridad`): password, connected accounts, active sessions.
- **Profesionales** (`/app/ajustes/profesionales`): relationships, scopes, invitations,
  revoke.
- **Privacidad social** (`/app/ajustes/privacidad-social`): profile visibility, streak
  visibility, weekly summary visibility, blocked members, public profile preview.
- **Datos y privacidad** (`/app/ajustes/datos`): export, delete account, audit trail entry
  point, plain-language privacy summary with verifiable claims, and the Open Food Facts
  attribution (ODbL).
- **Auditoría** (`/app/ajustes/auditoria`): read-only event list with date/type filters,
  pagination, and a link to the affected object where safe.
- **Plan** (`/app/ajustes/plan`): current plan, entitlement summary, import allowance, AI
  availability, and the upgrade explanation. No checkout in the MVP.

## Professional shell

The professional shell has four primary tabs for trainers and three for nutritionists.
It requires an active coach plan; a member linked to the coach inherits pro member
entitlements. Detailed screens, flows, and resolved decisions are in
`docs/professional-tabs.md`.

### Primary tabs (4)

| # | Tab (UI) | Route | Job |
| --- | --- | --- | --- |
| 1 | **Clientes** | `/pro/clientes` | Find a linked member and open their scope-limited detail. |
| 2 | **Plantillas** | `/pro/plantillas` | Build and reuse routine templates. Trainers only. |
| 3 | **Invitaciones** | `/pro/invitaciones` | Accept, decline, or review pending invitations. |
| 4 | **Perfil** | `/pro/perfil` | Bio, professional specialty, plan, account. |

Plantillas earns a tab because a trainer returns to it whenever they assign a routine;
it is not a setup screen. Nutritionists do not see it and keep three tabs. Invitaciones
keeps a tab and a badge because invitations arrive asynchronously and the tab is the
durable place to see pending and past invitations.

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

- Routine template editor (`/pro/plantillas/[id]`), opened from the Plantillas tab or
  the assign flow.
- Routine assignment flow: pick template, preview, note, confirm.
- Nutrition target proposal flow: values, preview, note, confirm.
- Relationship end confirmation.

## Authentication and onboarding (no tabs)

- Sign in, register, verify email, forgot/reset password.
- Onboarding: one step that asks only for the display name, then opens Hoy. The timezone
  is proposed from the browser (falling back to `Europe/Madrid` when it is missing or
  not a valid IANA zone); units default to kg and the theme to light. All three are
  changed in Ajustes. Later proposes may add an optional first action (create routine,
  log meal, import history). Locale is set to `es-ES` automatically and shown read-only
  in Ajustes > Perfil; onboarding does not ask for a language.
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
- Active state: `action.primary` icon and label; inactive is `text.secondary`. No solid
  fill, so the bar stays quiet. Expose the active item with `aria-current="page"`.
- Top bar: back or page title on the left; at most **three trailing 44 px controls**:
  assistant (pro members), notification bell, avatar. The title truncates first. There
  is no text badge in the bar; an import needing review is a dot on the bell plus the
  Hoy data-status card.
- Importar, Asistente, Comunidad, and Ajustes live in the avatar menu, grouped as
  **Herramientas** (Importar, Asistente, Comunidad) and **Cuenta** (Ajustes, sign out).
  Pro members get an assistant icon in the top bar as a shortcut, and contextual
  "Preguntar" actions appear in data views.
- Hide the bottom bar while the software keyboard is open during logging. Keep inputs and
  primary actions above the visual viewport with `dvh` and `visualViewport` handling.
  Session logging, food entry, and the recipe editor hide the bar by default.
- Use full-screen routes with a back action for Asistente, Importar, Comunidad, and
  Ajustes. A floating panel over the bottom bar competes with navigation and the
  keyboard.
- Short landscape (height < 600 px) uses this shell, not the tablet rail.

### Hoy on mobile

- Priority order: header, the three domain cards, week strip, first timeline item.
- Since nature-overhaul the three domain cards stack with the same content as on
  desktop (ring, meters, sparkline), not as a carousel. Each card is one navigation
  target of at least 44 px and shows numbers the bottom bar does not.
- No domain may be hidden behind a swipe.
- Replace the main chart with the week strip and two small weekly charts. Hoy is a
  briefing, not a second analytics screen.
- No quick actions or bottom sheets for logging. Cards only navigate.
- Above the fold: header and the domain cards. At least one item the member does not
  already know, such as a highlight, a pending proposal, or the distance to a target,
  appears on the first screen.

### Entreno on mobile

- Routine cards and history lists are naturally mobile-friendly.
- The session logger is the hardest screen: one set per card row, numeric keypads,
  large touch targets (no steppers in the MVP), no horizontal table, sticky finish action pinned to the bottom edge
  (the bottom bar is hidden in this focused flow).
  There is no rest timer in the MVP.
- Exercise selection uses a searchable full-screen list, not a nested dropdown.
- Do not hide the finish action behind the keyboard or a scroll position.

### Nutrición on mobile

- Order from the top: title, **Día / Recetas / Objetivo** segments, then for Día the
  date strip and macro summary, then meals. Segments never sit at the bottom or beside
  the tab bar.
- Date switcher plus macro summary stay above the meals.
- Food search is a full-screen route, not a modal inside a modal.
- Quantity and unit entry use a bottom sheet with a numeric keypad and recent foods.
  There is no favorites flag in the MVP.
- Recipe editor is the second-hardest screen. Use a step flow (ingredients, servings,
  review) rather than a dense desktop form; keep advanced editing for tablet/desktop
  if needed.
- Target accept/override/reject is a simple confirmation sheet.

### Progreso on mobile

- One chart at a time, one highlighted series, fewer ticks, and a text summary.
- Domain selector (Cuerpo / Entreno / Nutrición) is the screen's only segmented
  control. The range is a compact "30 días ▾" button that opens a sheet, so two rows of
  identical pills never stack.
- Replace data tables with stacked definition rows. Offer the full table behind an
  expandable "Ver datos" section.
- Never require horizontal scrolling for primary content.

### Importar on mobile

Upload and batch status are fine; column mapping, duplicate review, and per-record
correction are the hard parts. The MVP commits to a path for the supported providers
instead of leaving a dead end.

- Hevy, Strong, and MyFitnessPal batches complete on mobile: review uses a
  one-decision-per-screen wizard for duplicates, unmapped exercises, and low-confidence
  records, never a compressed table.
- Generic CSV column mapping is desktop/tablet only. On a phone it shows an explicit
  handoff state that names what remains and why, and the batch stays saved until it is
  finished on a larger screen.
- Upload, validation, batch status, and revert work on every device.
- If the wizard proves too large for the schedule, the first descope is generic CSV,
  not the mobile path for the three supported providers.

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
- Four tabs fit the bottom bar for trainers: Clientes, Plantillas, Invitaciones, Perfil.
  Nutritionists see three: Clientes, Invitaciones, Perfil.
- Client detail has four internal tabs; use scrollable tabs, and show only granted
  scopes.
- Routine assignment and target proposal are long forms. Make the common path
  mobile-usable (pick routine, preview, confirm; enter target values, preview,
  confirm) and keep advanced editing for larger screens.
- Trainers often work from a phone in the gym, so Plantillas and routine assignment
  are mobile-first.
- Invitations use one-decision rows with accept/decline and a pending badge on the tab.

### Auth and onboarding

- One decision per step, large inputs, correct `inputmode` and `autocomplete`.
- Do not require a long profile form before the first useful action.

## Navigation state and history

- Each primary tab owns an independent navigation stack and scroll position. Switching
  tabs preserves both; switching back restores the exact list, segment, and date.
- In-tab state is URL-addressable: `?fecha=YYYY-MM-DD` (Nutrición Día), `?rango=7|30|90`
  and `?dominio=cuerpo|entreno|nutricion` (Progreso), `?segmento=rutinas|sesiones`
  (Entreno). Nutrición's Recetas and Objetivo segments are subroutes
  (`/app/nutricion/recetas`, `/app/nutricion/objetivo`), so their state survives a
  refresh too. Refresh and deep links restore the same view.
- Tab switches use `replaceState`; opening a detail pushes history. Browser and in-app
  back behave the same way.
- Back from a detail returns to the exact list state, not the tab root or the top of the
  page. Focus returns to the row that opened it.
- Global surfaces (Importar, Asistente, Comunidad, Ajustes, Notificaciones) open over
  the current tab, hide the bottom bar, and return to their origin on back or close.
- Focused flows (session logger, food entry, recipe editor, import review) hide the
  bottom bar. List-to-detail screens keep it.
- After saving a flow, land on the created or updated object's detail. After a dismissible
  flow, return to its origin. Do not dump the member on the tab root.
- Tab roots never stack in history; pressing back at a tab root follows normal browser
  behavior instead of cycling through tabs.

## Navigation invariants for future screens

These are durability rules. A new surface that breaks one of them needs an explicit
decision, not a local workaround.

1. **Destination budget.** Never more than four member primary tabs or four professional
   primary tabs. A fifth destination must replace one or become a global surface.
2. **Global tools never take a tab.** A new occasional tool joins Herramientas; it does
   not consume a daily slot.
3. **One canonical entry per viewport.** Discovery entries on Hoy, in empty states, and
   in contextual actions are allowed, but the menu entry is fixed by this document.
4. **One segmented control per screen.** A second filter is a button, menu, or sheet.
5. **Mobile top bar budget.** Three trailing 44 px controls at most. The title truncates.
   No text badges; status is a dot on the bell plus the owning card.
6. **No dead ends.** Every destination is reachable without a screen that only exists
   inside another screen's content. Every empty state offers a forward action.
7. **One primary action per screen.** Secondary actions are text links, not competing
   filled buttons.
8. **State is preserved and addressable.** Follow "Navigation state and history".
9. **Chrome follows focus.** Focused flows hide the bottom bar; list/detail keeps it.
   Destructive actions never live in the tab bar or the top bar.
10. **Labels are Spanish, one word, short.** No ampersands, no "& IA", no mixed-language
    labels. The longest current label, "Nutrición", fits 390 px at 11–12 px.
11. **Summary tiles must add information.** A Hoy tile that only repeats a bottom-bar
    destination is not allowed on mobile; it must show a number, delta, or state the
    member did not already have.
12. **Every new surface ships with:** route, canonical entry, back behavior, empty state,
    loading and error states, state preservation, accessible names for icon-only
    controls, and a 390×844 check in both themes.

## Mobile acceptance checks

- 390×844 with keyboard open: no input or primary action hidden.
- Bottom bar never overlaps content, sticky actions, or safe areas.
- All primary flows work with one hand and 44 px targets.
- No horizontal scrolling for primary content.
- Charts have a text summary and an accessible data alternative.
- Session logging, food logging, and target confirmation complete without a
  desktop-only step.
- Hevy, Strong, and MyFitnessPal imports complete on mobile; generic CSV has an explicit
  handoff state, not a compressed table.
- 844×390 landscape uses the bottom bar, not the tablet rail.
- The top bar never shows more than three trailing controls or a text badge.
- Switching tabs restores scroll, segment, and date; refreshing a deep-linked view
  restores the same state.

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
/app/ajustes/perfil
/app/ajustes/preferencias
/app/ajustes/seguridad
/app/ajustes/profesionales
/app/ajustes/datos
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
- Professional primary tabs: **4** for trainers, **3** for nutritionists.
- Member global surfaces: **4** (Importar, Asistente, Comunidad, Ajustes), plus a
  notification center at `/app/notificaciones`.
- Public routes: **1** (`/u/[handle]`).
- Auth/onboarding: **4–5** screens.
- Contextual feature screens: routine editor, session logger, food search, recipe
  editor, import review, batch detail, client detail, template editor,
  assignment/proposal forms, friend requests, public profile preview, privacy settings.

This is intentionally not a screen-count target. Features are sliced by behavior;
the IA only fixes where behavior lives.

## Decisions

Resolved:

- Four member tabs. Comunidad, Import, Assistant, Settings, and the notification center
  stay outside the tab bar.
- Four tabs: Hoy, Entreno, Nutrición, Progreso.
- Comunidad is a global surface, not a fifth tab, for the MVP.
- Desktop shows the four primary destinations plus a Herramientas group in the sidebar.
  Tablet uses an icon rail with a top-bar Herramientas overflow. Mobile keeps the
  global tools in the avatar menu, plus the assistant icon.
- The mobile top bar has a hard budget of three trailing 44 px controls and no text
  badge. Import review is a dot on the bell and the Hoy data-status card.
- Hoy stacks its three domain cards on mobile; each shows numbers and progress, so it
  never repeats the bottom bar as bare navigation rows.
- Ajustes is a grouped index; every section is a subroute, including Perfil and
  Preferencias. "Datos y privacidad" is `/app/ajustes/datos`.
- Professional shell: four tabs for trainers (Clientes, Plantillas, Invitaciones,
  Perfil) and three for nutritionists. Plantillas is not a secondary screen.
- Short landscape uses the mobile shell, and the tablet rail requires at least 600 px
  of height.
- Navigation state is preserved per tab and addressable in the URL; see "Navigation
  state and history".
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
