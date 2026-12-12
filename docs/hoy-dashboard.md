# Hoy Dashboard: Cross-App Inventory and FitOS Content Model

Status: settled for implementation. This defines what the **Hoy** tab contains. It does not
define final layout, component code, or implementation.

## Purpose and constraint

Hoy is the member's read-only daily briefing. It answers:

- What is the state of my training, nutrition, and progress today?
- What happened this week, and is it moving in the right direction?
- Is anything waiting for me: a professional proposal, an import, or a review?
- Can I trust what I am seeing?

Hard constraint: **Hoy contains visual information and navigation shortcuts only.**
No logging, no starting a workout, no adding food, no editing targets, no uploading.
The only allowed interactions are navigation and layout customization (show, hide, or
reorder cards). A card may open the relevant tab or detail screen. Empty states link
to the right tab; they do not open a form.

## Method and caveat

This inventory is based on public support documentation, product pages, and reviews
from 2025–2026. App dashboards change frequently; treat this as a pattern inventory,
not a pixel reference. The goal is to identify what health/fitness apps consider
worth showing at a glance, then filter it through FitOS's actual MVP data.

## Part 1: Cross-app inventory

| App | Category | Home surface | What it shows there | Worth borrowing for FitOS |
| --- | --- | --- | --- | --- |
| **Apple Health** | Aggregator | Summary | User-pinned health categories, algorithmic highlights, long-term trends, profile/settings entry. Cards open detail; no logging on Summary. | Pinned/customizable cards, one timely highlight, tap-through, trends separated from today. |
| **Google Health (Fitbit)** | Aggregator + wearable | Today | Customizable metrics (steps, weekly cardio load, readiness, sleep, vitals), recent exercise/sleep, coach messages. Separate Fitness/Sleep/Health tabs. | Customizable tiles, recent events, one timely insight, clear separation between today and long-term. |
| **Samsung Health** | Aggregator + wearable | Today | Steps, active time, calories, heart rate, sleep, stress, SpO2, food/water; customizable trackers; combined health view. | Compact tracker grid, daily goals, user-controlled trackers. |
| **WHOOP** | Recovery/performance | Home | Three dials (Sleep, Recovery, Strain), My Day, My Plan, customizable My Dashboard, stress/cycle insights. | Three hero metrics, plan progress, fixed top + customizable secondary tiles, single scrolling view. |
| **Oura** | Recovery/sleep | Today | Shortcuts to Readiness, Sleep, Activity, Cycle, Heart Rate, Stress, Glucose; daily highlight; timeline of the day; discoveries. Vitals tab holds detailed cards and baselines. | Daily highlight, timeline, score shortcuts, baseline context, dynamic "what matters now" card. |
| **Garmin Connect** | Performance/wearable | My Day | Steps, intensity minutes, floors, calories, heart rate, stress, Body Battery, sleep score, training readiness/status, VO2 max, upcoming workouts, hydration, weight, challenges. | Training status/load, My Day event list, readiness concept only if data supports it, goal progress. |
| **Strava** | Social/endurance | Home / You | Activity feed, weekly progress, training log, fitness/freshness, goals, challenges, segments, personal records. | Weekly progress, training log, PRs. Do not copy the social feed or challenges. |
| **TrainingPeaks** | Endurance coaching | Dashboard | Fitness (CTL), fatigue (ATL), form (TSB), weekly TSS, planned vs completed, compliance. | Planned vs completed, load/fatigue/form only if the data model supports it. |
| **Hevy** | Strength training | Home | Recent workouts/feed, routines, start workout, weekly stats, volume, muscle split, personal records, streaks, progress photos. | Recent workouts, weekly volume, muscle distribution, PRs. No social feed. |
| **Strong** | Strength training | Home | Start workout, templates, history, measurements, personal records, estimated 1RM, total weight lifted, charts. | Measurements, PRs, simple charts, weekly/monthly summary. |
| **MyFitnessPal** | Nutrition | Today | Calories consumed/remaining and macros at the top, meals, healthy habits (water, exercise, steps), weight, streaks, date picker. | Calories/macros summary, meal summary, weight card, date context. No logging actions on Hoy. |
| **Cronometer** | Nutrition | Diary/dashboard | Calories/macros, micronutrients, food diary, biometrics, fasting timer, water, reports. | Macro summary, nutrient coverage, biometrics. Avoid 95-nutrient density on a home screen. |
| **MacroFactor** | Nutrition coaching | Dashboard | Estimated expenditure, weight trend, calorie/macro targets, weekly check-in, adherence, habits. | Expenditure/weight trend, adherence, weekly check-in, target vs actual. |
| **Trainerize** | Professional coaching | Insights dashboard | Client compliance, workouts logged, nutrition compliance, habits, progress photos, sign-ins, metrics. | Professional card: pending proposals, compliance, client status. Member sees proposals, not a coach dashboard. |
| **Eight Sleep** | Sleep | Home | Sleep score, stages, HRV, resting heart rate, respiratory rate, temperature, trends. | Nothing in the MVP: no sleep data. Useful as a future integration reference. |
| **Levels / glucose apps** | Metabolic | Home | Glucose stability, meal responses, metabolic score, trends. | Nothing in the MVP: no CGM data. Useful as a future integration reference. |

## Part 2: What the category converges on

Across very different apps, the same seven patterns recur:

1. **Two to four hero metrics, not ten.** WHOOP uses three dials; Oura uses three
   scores; Apple leads with activity rings; Fitbit/Google leads with readiness,
   sleep, and cardio load. The home screen is a hierarchy, not a data dump.

2. **Goal progress is visual.** Rings, bars, and gauges show consumed vs target,
   sessions vs plan, or steps vs goal. The number matters less than the distance to
   the goal.

3. **A "today" timeline or recent-events list.** Oura, WHOOP, Google Health, and
   MyFitnessPal all show what happened today in chronological order.

4. **One timely insight.** Apple has Highlights; Oura has a daily highlight; Google
   Health Coach sends morning/post-workout/evening messages. The insight explains
   what changed and why it matters.

5. **Weekly or long-term context.** WHOOP, Oura, Strava, TrainingPeaks, and
   MacroFactor all pair today with a trend. A single day is not progress.

6. **Customization.** Apple pins categories; Google, WHOOP, Oura, and Samsung let
   users choose or reorder tiles. The default is opinionated; the user can adjust.

7. **A social or professional layer.** Strava adds community; Trainerize adds coach
   oversight. FitOS's equivalent is scoped professional collaboration, not a feed.

Patterns that do **not** fit FitOS's MVP:

- Readiness, recovery, strain, sleep, HRV, stress, SpO2, glucose, and Body Battery
  scores. FitOS has no wearable or CGM data. Showing them would be fabricated.
- Social feeds, leaderboards, challenges, and achievement badges. Not in scope. The
  streak badge is a metric, not a gamified reward.
- Composite "health scores" without a defined, validated formula.
- Logging actions on the home screen. Hoy is read-only.
- Dense micronutrient tables or full analytics. Those belong in detail tabs.

## Part 3: What FitOS can actually show in the MVP

| Domain | Available now | Not available now |
| --- | --- | --- |
| Training | Sessions, exercises, sets, reps, weight, volume, duration, cardio distance and optional heart rate, routines, assigned routines, source/provenance. | Sleep, HRV, resting heart rate, readiness, strain, TSS, RPE, planned schedule, wearable data. |
| Nutrition | Meals, meal items, foods, recipes, calories, protein/carbs/fat, daily targets, professional-proposed targets, source/provenance, estimates. | Water, fasting, micronutrient scoring, CGM/glucose, photo estimation. |
| Progress | Weight, optional waist, dated measurements, trends, one optional weight goal with server-computed remaining kilograms and progress. | Body fat, progress photos, full circumference suite, goal-date projections, predictions. |
| Imports | Batch status, source, counts, unresolved review items, provenance. | Real-time sync, wearable imports. |
| Professionals | Relationships, scopes, pending routine assignment or target proposal. | Messaging, video, real-time chat, full meal-plan assignment. |
| AI | Extraction review queue and assistant (separate screen). | Autonomous writes, medical advice. |

This table is the filter. If a pattern from Part 1 needs data in the right column,
it does not go on Hoy in the MVP.

## Part 4: Proposed Hoy inventory

Nine content modules (1–8 and 10), an automatic empty state (9), and a layout
customization mode. Modules 1–2 are fixed: the daily header and the three domain
tiles. Modules 3–8 and 10 are conditional, data-dependent, and customizable. On a
typical populated day, aim for six visible modules; professional, data-status, and
social cards appear only when there is something to say. If the screen still feels
dense, collapse Weekly pulse and Highlights into one section before hiding another
module.

| # | Module | Question it answers | Primary data | Visual | Navigation |
| --- | --- | --- | --- | --- | --- |
| 1 | Daily header | What day is it, and is there anything here yet? | Date, today's log counts, streak | Serif date, greeting, summary line, streak badge | Streak sheet |
| 2 | Domain tiles | How am I doing in training, nutrition, and progress? | Sessions/volume, calories/macros, weight/waist | Three cards with one big number, one secondary, and a ring, meter or sparkline; in one row on desktop and stacked on mobile | Entreno, Nutrición, Progreso |
| 3 | Week strip | Did I show up this week? | 7 days × training, nutrition, weight | 3-row, 7-column filled/partial/empty grid | Progreso weekly |
| 4 | Today timeline | What happened today, in order? | Sessions, meals, measurements, imports, proposals | Vertical timeline with time, icon, summary, source badge | Relevant detail |
| 5 | Weekly pulse | Is the week trending in the right direction? | Volume by day, calories vs target by day | Two small-multiple charts with a text summary | Progreso |
| 6 | Highlights | What changed or needs attention? | Rule-based deltas and thresholds | 1–3 cards with severity, one sentence, mini metric | Relevant tab |
| 7 | Professional card | Is anyone collaborating with me, and is something pending? | Active relationships, scopes, proposals | Initials avatar, role, scope chips, proposal summary | Ajustes > Profesionales or detail |
| 8 | Data status | Can I trust the data, and is anything pending? | Last import, batch status, review count, provenance | Compact status card with badges | Importar |
| 9 | Empty state | What do I do when there is nothing? | No data | One-line explanation plus a single Importar action, below the fixed domain tiles | Importar |
| 10 | Social card | What are my friends' streaks, and what am I sharing? | Opted-in friends' streaks, own visibility | Compact friend rows, streak, visibility chip | Comunidad |

**Layout customization** is a mode, not a visible card: the member can show, hide,
and reorder modules 3–8 and 10, with the header and the three domain tiles fixed.
Preferences persist per member and can be reset to the default. On mobile the domain
module renders as the stacked cards described in Part 5; it stays one fixed module.

### 1. Daily header

- Spanish date: "Martes, 10 de noviembre".
- Time-based greeting: "Buenos días", "Buenas tardes", "Buenas noches".
- One summary line of neutral counts, computed from today's data:
  - Full: "2 comidas · 1 sesión · peso".
  - Partial: "1 comida".
  - Empty: "Aún no hay registros hoy."
- Counts only for data that exists. No score, judgment, or "quick add" button.

### 2. Domain tiles

Each tile is a navigation shortcut. It shows one primary value, one secondary value,
and a tiny visual. It never shows a full chart.

**Entreno**

- Primary: sessions this week, for example "2 sesiones".
- Secondary: strength volume this week, for example "12.450 kg". It never switches to
  duration; a cardio session counts as a session and adds no volume.
- Context: "Última: Torso A · ayer" only when the most recently performed unarchived
  routine was performed within the last 30 days. Older routines add no context, and the
  tile still links to Entreno.
- Visual: weekly target ring with sessions against the target (for example "4/3") and
  the streak badge when there is a streak.
- Empty: "0 sesiones esta semana" with the ring at 0.
- Do not say "hoy toca" unless a routine is explicitly scheduled. FitOS has
  routines, not a weekly calendar, in the MVP.

**Nutrición**

- Data: `GET /nutrition/day` (`totals`, `target`, `remaining`); nothing is computed on Hoy.
- With a target: a ring with today's kcal against the target, the remaining kcal (for
  example "700 kcal restantes de 2.180 kcal"), and protein, carbs and fat as meters
  against their targets.
- Without a target: today's kcal and the grams of each macro, without ring or meters, and
  a quiet link to set a target (for example "Fijar un objetivo").
- Empty: "Aún no has registrado comidas hoy" and an «Añadir comida» link that opens
  Nutrición; Hoy never opens the form itself.
- If the data is imported or estimated, show a small source/estimate badge.

**Progreso**

- Primary: latest weight, for example "78,4 kg".
- Secondary: change over the last 14 days when there are at least three points;
  otherwise "Sin tendencia todavía". This is a simple delta; the smoothed line in
  Progreso is a different calculation.
- Context: waist "84 cm" only if recorded.
- Visual: weight trend sparkline; with a weight goal the goal is a dashed line on it.
- Goal: with a weight goal, "Meta 77,0 kg" and "Faltan 2,3 kg" with a meter of the
  progress, or a neutral "Meta alcanzada"; the remaining kilograms and the progress come
  from `goal` of `GET /progress/body`. Without a goal the tile shows no goal line.
- Empty: "Sin mediciones".

### 3. Week strip

This is the signature FitOS module: cross-domain consistency at a glance.

- Columns: Monday to Sunday, in the member's timezone (default `Europe/Madrid`).
- Rows: Entreno, Nutrición, Peso.
- Cell states:
  - **Registrado**: a session, at least one meal, or a measurement exists.
  - **Parcial**: nutrition only, when some but not all of the member's configured
    meals are logged. The default meal pattern is breakfast, lunch, dinner, with
    snacks optional.
  - **Sin registro**: no data.
- Do not mark a training day as "failed" for being a rest day. Use neutral language:
  "sin sesión", not "fallo".
- Provide an accessible table alternative with date, domain, and state.
- Legend: "Registrado · Parcial · Sin registro".
- Link to Progreso with the week view selected.
- This module measures **logging consistency**, not goal adherence. Adherence lives
  in Highlights and Weekly pulse.

### 4. Today timeline

- Chronological list of today's relevant events:
  - Session logged or imported.
  - Meal logged or imported, summarized by meal (for example "Comida · 620 kcal"),
    not every food item.
  - Body measurement.
  - Import batch completed.
  - Professional routine assignment or target proposal.
- Each event: time, icon, title, one-line summary, source badge.
- Limit to six events; if there are more, show a "Ver todo" link to the relevant tab.
- Empty: "Hoy aún no hay actividad registrada." with navigation links, not logging
  actions.
- No edit or delete controls here.

### 5. Weekly pulse

Two small multiples, both Monday–Sunday:

- **Training volume by day**: bars. Missing days are empty, not zero.
- **Calories vs target by day**: line or area with a target line. If there is no
  target, show calories only.
- Text summary is mandatory, for example: "Volumen 12% más alto que la semana
  pasada. Calorías dentro del objetivo 4 de 7 días."
- If there are fewer than two days of data, hide the module rather than showing a
  misleading chart.
- Link to Progreso for 30/90-day views.

### 6. Highlights

One to three rule-based insights, ordered by importance:

1. **Data quality**: pending import review or estimated values that need review.
2. **Professional**: a new routine assignment or target proposal.
3. **Adherence**: calories or protein outside target for N of the last 7 days.
4. **Trend**: volume, weight, or waist change beyond a threshold.

Each card:

- Icon and severity: positive, attention, neutral.
- One sentence with the number and the comparison window.
- A small metric or sparkline.
- A link to the relevant tab.

Examples:

- "Proteína por debajo del objetivo 3 de los últimos 7 días."
- "Volumen de entrenamiento +12% vs. la semana anterior."
- "Peso estable en los últimos 14 días."
- "4 registros importados pendientes de revisión."

Rules:

- Deterministic and computed in code. No AI needed.
- If an insight is AI-generated later, label it "Sugerencia IA" and validate it
  against data before display.
- Do not repeat the same insight every day if nothing changed. Show it when a
  threshold is crossed or a window closes.
- No medical advice, diagnosis, or fear-based language.

### 7. Professional card

Only when at least one relationship is active.

- Professional name or initials, role (trainer/nutritionist), and granted scopes.
- Pending action first: "Nueva rutina asignada", "Objetivo nutricional propuesto".
- Otherwise: up to two active relationships with scope chips, then a "Ver todos" link.
- Link to Ajustes > Profesionales, or to the relevant routine/target detail.
- No messaging, chat, or video in the MVP.

### 8. Data status card

Only when there is something to report:

- An import in the last 30 days.
- A batch in progress or failed.
- Unresolved review items.
- A significant share of estimated or imported data.

Content:

- Last import: source, date, status.
- Counts: accepted, rejected, pending review.
- Badges: "Importado", "Estimado", "Manual".
- Link to Importar.
- No upload action on Hoy.

### 9. Empty state

When the member has no training, nutrition, or progress data:

- It replaces modules 3–8 and 10 rather than appearing alongside them. The header and
  the three domain tiles stay fixed.
- One short explanation: "Tu resumen aparecerá aquí cuando empieces a registrar."
- A single **Importar** action follows the fixed tiles, because a new member often starts
  by importing history. Entreno, Nutrición, and Progreso are already reachable from the
  fixed tiles, so the empty state does not repeat them.
- No logging action, no modal, no wizard on Hoy.

### 10. Social card

Only when the member has opted into sharing and has at least one friend.

- Friend rows: initials avatar, display name or handle, current streak, and this week's
  completed session count. Every viewer sees the same allowlisted fields; plan tier
  never changes visibility. The member's privacy settings still decide what is shared.
- The member's own row is shown first, with a visibility chip: "Privado", "Amigos",
  or "Público".
- If the member has no friends or has sharing disabled, the card is hidden. A small
  entry point in Ajustes > Privacidad social explains how to enable it.
- No leaderboard, ranking, or "who is ahead" framing. Friends' streaks are shown as
  context, not competition.
- Link to Comunidad for friend requests, profile preview, and privacy controls.
- No calorie, weight, meal, or body-measurement data is ever shown in this card.

### 11. Customizable layout

A layout mode, not a content card.

- The member can show, hide, and reorder modules 3–8 and 10. The daily header and the
  three domain tiles are fixed.
- The three domain tiles are one module and cannot be hidden.
- Default order is the one in Part 4.
- Provide move-up/move-down controls and a keyboard-accessible reorder path. Do not
  rely on drag-only interaction.
- Persist preferences per member, with a "Restablecer diseño" action.
- The customization entry point is a quiet "Editar Hoy" control in the Hoy content
  header, not a primary action on the dashboard and not in the avatar menu. The avatar
  menu is reserved for global tools and account actions.
- Hidden modules do not fetch or compute their data unnecessarily.

### Streak rules

A daily streak that requires logging every day is easy to understand but can
encourage overtraining, compulsive logging, or disordered eating. FitOS therefore uses
one streak: **weekly training consistency**.

- **Definition:** consecutive completed weeks in which the member met the weekly session
  target. Rest days inside a week are part of the plan and do not break it.
- **Week:** Monday 00:00 to Sunday 23:59 in the member's profile timezone. A session
  belongs to the week of its start time, even if it ends after midnight. A timezone
  change can reclassify sessions near the boundary and recomputes the streak.
- **Target:** member-set in Entreno, default 3. Each week uses the target in effect when
  it started. A target change applies from the next Monday and never re-evaluates past
  weeks.
- **Missed week:** a completed week below target resets the streak to zero. There is no
  grace week.
- **Current week:** does not count until it is complete. The streak detail shows current
  progress separately, for example "2 de 3".
- **Deleted or reverted data:** recompute immediately from the remaining sessions. The
  streak may shrink or reset. Shared projections and caches refresh on the same write.
- **Display:** header badge shows completed weeks, for example "4 semanas". Detail on tap
  opens a read-only sheet with the current streak, best streak, this week's progress, and
  the rule in plain language.
- **No target:** use the default of 3 sessions per week. Do not infer it from a routine.
- **No pressure:** no countdown, no "don't lose your streak" notification, and no
  nutrition or progress streak. Those would reward compulsive logging or scale checking.

### Social and privacy rules

Default posture: **private**. Sharing is explicit, granular, and revocable.

Visibility tiers:

| Tier | Who can see it |
| --- | --- |
| Privado | Only the member. Default for everything. |
| Amigos | Accepted mutual friends. |
| Público | Anyone with the profile link or handle. |

Shareable fields in the MVP:

- Handle, display name, a generated initials avatar, and optional short bio.
- Training streak and this week's completed session count (weekly consistency). No
  health detail.

Never shared in the MVP:

- Calories, macros, meals, recipes, or nutrition targets.
- Weight, waist, or any body measurement.
- Imported files, provenance payloads, or raw health records.
- Professional relationships, scopes, or messages.
- Private notes or AI conversations.

Friend model:

- Mutual friend requests, not followers. A friendship exists only after both sides
  accept.
- Discovery by handle or invite link. No email address search and no contact upload.
- Block, remove, and report actions. Reporting creates an auditable moderation item and
  emails the operator. Reports are triaged manually; there is no admin console in the MVP.
- No direct messaging in the MVP. That is a separate feature with its own safety
  requirements.

Public profile:

- Route `/u/{handle}`.
- Only opted-in fields are rendered. A private profile returns a minimal "perfil
  privado" page.
- `noindex` always; public does not mean search-engine indexed.
- No health data, no professional data, no import data.
- The member can preview exactly what others see before publishing.

Privacy controls:

- Per-field visibility: profile, streak, weekly summary.
- Change visibility at any time; changes apply on the next request, not after a
  cache expires.
- Blocking removes the friendship and hides both profiles from each other.
- Export includes social data; account deletion removes profile, friendships,
  requests, and blocks.
- A short plain-language explanation of what is public, what is shared with friends,
  and what is always private.

### Data implications

This social layer adds:

- `Member Profile`: handle, display name, bio, generated initials avatar, visibility.
- `Moderation Report`: reporter, reported member, reason, note, timestamps, reported
  handle, public-profile snapshot, and an `open`, `actioned`, or `dismissed` state.
- `Friend Request` and `Friendship`: requester, recipient, status, timestamps.
- `Block`: blocker, blocked member, reason (optional).
- `Privacy Settings`: per-field visibility.
- `Streak`: derived from completed training weeks and the target locked at each week's
  start. Treat it as a computed projection; do not make it the source of truth.
- Public endpoints for profile lookup and friend summaries, with authorization and rate
  limits: 60 requests per minute per IP for profile and handle resolution, 10 friend
  requests per member per day, and 5 reports per member per day.
- Audit events for visibility changes, blocks, and reports.

### Scope impact

This is a real expansion, not a small addition. It adds a new surface, a public
route, a friend graph, a privacy matrix, moderation basics, and a new set of
authorization tests. With a solo, 8–12 week part-time build, it competes directly
with the core training, nutrition, import, AI, and professional epics.

Sequencing in the MVP:

1. Customizable Hoy and the training streak first.
2. Privacy settings, blocking, reporting, and the public profile preview.
3. Opt-in public profile.
4. Friends and shared streaks.
5. In-app friend-request notifications, if they survive the schedule.

If the schedule slips, defer friend requests and their in-app notifications first, keep
the public profile, privacy matrix, blocking, and training streak. Do not ship a public profile
without the privacy matrix, blocking, and deletion/export coverage.

## Part 5: Layout intent

### Desktop

```text
┌ Header: date · greeting · summary line · streak ──────────────────────┐
├ Entreno tile ────────┬ Nutrición tile ───────┬ Progreso tile ────────┤
├ Week strip (7/12) ───────────────────────────┬ Today timeline (5/12) ┤
├ Weekly pulse: volume chart ──────────────────┬ Calories chart ───────┤
├ Highlights (1–3 cards) ──────────────────────────────────────────────┤
├ Professional card (conditional) ─────────────────────────────────────┤
├ Data status card (conditional) ───────────────────────────────────────┤
├ Social card (opt-in) ─────────────────────────────────────────────────┤
└──────────────────────────────────────────────────────────────────────┘
```

### Mobile

1. Header with streak badge.
2. The three domain cards, stacked, with the same content as on desktop (since
   nature-overhaul; see the staging section at the end). They are one fixed module and
   never a carousel.
3. Week strip.
4. Today timeline.
5. Weekly pulse, two stacked small charts.
6. Highlights.
7. Professional card.
8. Data status card.
9. Social card, if sharing is enabled and there are friends.

Above the fold at 390×844: header and the domain cards. The first screen must include
at least one item the member does not already know, such as a highlight, a pending
proposal, or the distance to a target. No horizontal
carousel that hides a domain. The layout is customizable, but the header and the
domain cards stay fixed; the default order above is the one most members should see.

## Part 6: Visual and data rules

- Hero numbers use Fraunces; labels and tabular numbers use Figtree.
- Sparklines have no axes. Weekly charts have minimal axes and a text summary.
- Color is never the only signal; pair it with an icon, label, or pattern.
- All data cards are navigation links with visible focus states and 44 px targets.
- The only non-navigation controls on Hoy live in the layout customization mode:
  show/hide and move up/down. They must be keyboard accessible and must never look
  like logging or starting actions.
- Imported and estimated values carry a source badge.
- All numbers are computed server-side. No model inference for totals, deltas, or
  adherence.
- Timezone defaults to `Europe/Madrid`; weeks start on Monday.
- If a target is missing, show the consumed value without a progress bar.
- If there are fewer than three weight points in the last 14 days, show the value without
  a trend. Otherwise show the change over that 14-day window as a simple delta. The
  smoothed moving average belongs to Progreso and is not shown here.
- Historical calorie adherence uses the target that was active on each day, not
  today's target.
- Hoy never switches the volume: strength volume counts strength sessions only, and a cardio session counts as a session in the week and adds no volume.
- If data is stale or an import failed, say so in the data status card.

## Part 7: What not to put on Hoy

- Readiness, recovery, strain, sleep, HRV, resting heart rate, stress, SpO2, glucose,
  Body Battery, steps, or water. FitOS has no source for these in the MVP.
- Public activity feed, leaderboards, challenges, or badges. Friends' streaks are
  included; a public feed is not.
- Public nutrition, weight, meal, or body-measurement sharing. These stay private.
- Composite health or wellness scores without a defined formula.
- Logging actions, quick-add, start-workout, or edit controls.
- Full tables, micronutrient breakdowns, or long-term analytics.
- AI chat. The assistant is a separate screen.
- Notifications. They belong in the notification surface.
- Clinical or medical claims.

## Part 8: Decisions and resolved details

### Confirmed direction

1. **All modules in the table are in scope, including the empty state.** Keep them and
   remove a module only if implementation shows it does not fit; do not pre-emptively
   cut.
2. **Customizable Hoy.** Show, hide, and reorder modules 3–8 and 10; the header and the
   three domain tiles are fixed; preferences persist and reset is available.
3. **One streak: weekly training consistency.** It is the only streak and the only one
   shareable. Nutrition and progress streaks are out, because they would reward
   compulsive logging or scale checking.
4. **Social in the MVP.** Opt-in public profile, friends' streaks, and
   user-configurable privacy are part of the MVP.
5. **Comunidad is a global surface**, not a fifth tab.
6. **Mutual friends, private by default, block and report.** Followers, public feeds,
   leaderboards, challenges, and direct messaging stay out.
7. **Allowlisted public fields.** Handle, display name, generated initials avatar, bio,
   training streak, and weekly consistency only. No health data, ever.

### Resolved details

1. **Which modules can be hidden?** Resolved: the header and the three domain tiles are
   fixed; modules 3–8 and 10 are customizable; the empty state is automatic.
2. **Streak rule details:** resolved. Only training counts. Completed weeks only,
   Monday–Sunday in the member's timezone, session start time, strict reset on a missed
   week, immediate recompute after deletion or revert, and the target locked at week
   start. Nutrition and progress streaks are out.
3. **Moderation model:** resolved. Reports are audited and emailed to the operator, who
   triages them manually with no in-app console. A report keeps a snapshot of the public
   profile fields, is retained for 12 months, and is anonymized if the account is
   deleted. Blocking and the rest of the trust-and-safety gate must ship before any
   public profile.
4. **Social notifications:** resolved. Friend requests produce in-app notifications only;
   there is no member-facing social email and no streak-pressure notification. A
   notification center at `/app/notificaciones` is the durable list.
5. **Handle policy:** resolved. Lowercase, 3–30 characters, letters, numbers, underscore,
   and hyphen only, must start with a letter, reserved names blocked, changeable at most
   once per 30 days, and old links resolve to a safe not-found.
6. **Week strip semantics:** resolved. Logging consistency on the strip; adherence lives
   in Highlights and Weekly pulse.
7. **Charts:** resolved. Two small multiples, hidden when there are fewer than two days
   of data.
8. **Timeline granularity:** resolved. Meal summary, not individual foods; at most six
   events, then "Ver todo".
9. **Professional card:** resolved. Pending action first, then up to two active
   relationships plus "Ver todos"; hidden when neither exists.
10. **Data status:** resolved. Only when there is a recent import, a failure, or pending
    review.
11. **Weight window:** resolved. A 14-day window with at least three points; otherwise no
    trend.
12. **Most recent routine:** resolved. The most recently performed unarchived routine,
    shown only if performed within 30 days, labelled as last performed and never as a
    schedule. There is no global active-routine flag and no weekly schedule.
13. **Daily summary line:** resolved. Neutral counts when data exists, for example
    "2 comidas · 1 sesión"; no score or judgment.

## Appendix: Sources

- Apple Health Summary: https://support.apple.com/en-us/104997 and
  https://support.apple.com/en-lb/guide/iphone/iphe3d379c32/ios
- WHOOP Home screen: https://www.whoop.com/us/en/thelocker/the-all-new-whoop-home-screen/
- Oura Today tab: https://support.ouraring.com/hc/en-us/articles/360058599753-How-to-Use-the-Oura-App
- Oura app redesign: https://ouraring.com/blog/new-oura-app-experience/
- Google Health app: https://support.google.com/googlehealth/answer/14237011
- Google Health redesign: https://support.google.com/googlehealth/answer/17068213
- MyFitnessPal Today tab: https://support.myfitnesspal.com/hc/en-us/articles/39985611667341-Your-Today-tab
- Garmin Body Battery: https://www.garmin.com/en-US/garmin-technology/health-science/body-battery/
- Garmin Training Readiness: https://www.garmin.com/en-US/garmin-technology/running-science/physiological-measurements/training-readiness/
- TrainingPeaks Form (TSB): https://help.trainingpeaks.com/hc/en-us/articles/204071764-Form-TSB
- Trainerize Client Insights: https://help.trainerize.com/hc/en-us/articles/46648417703956-Using-the-Client-Insights-Dashboard
- Trainerize progress tracking: https://help.trainerize.com/hc/en-us/articles/360033938972-Tracking-and-Measuring-Client-Progress
- MacroFactor dashboard: https://macrofactor.com/dashboard-revamp/
- MacroFactor weight trend: https://help.macrofactorapp.com/en/articles/21-weight-trend
- Hevy: https://www.hevyapp.com/
- Strong: https://www.strong.app/
- Strava Training Log: https://communityhub.strava.com/insider-journal-9/spotlight-on-the-training-log-1497
- Samsung Health: https://www.samsung.com/us/apps/samsung-health/
- Cronometer: https://cronometer.com/

## Delivery staging: propose 01

Hoy ships in stages, like the rest of the shell (see `information-architecture.md`). Propose 01 has strength sessions and weekly volume only: no nutrition, streak, imports, professionals or community.

Included in propose 01:

- Daily header: Spanish date, time-based greeting and the summary line of neutral counts (for example "1 sesión"). No streak badge until the streak exists.
- Domain strip with two tiles, Entreno and Progreso. There is no Nutrición tile or placeholder. Each tile navigates; none is an action.
- Today timeline, with sessions only, each linking to its detail.
- Empty state: "Tu resumen aparecerá aquí cuando registres tu primera sesión." with one navigation shortcut, **Crear tu primera rutina**, that opens Entreno. Hoy stays read-only: the shortcut is a link, not a form. Importar is not offered until it exists (propose 11).

Not included: week strip, weekly pulse, highlights, professional, data status and social cards, and layout customization. Each arrives with the propose that provides its data. The tile for Nutrición and the streak badge join with proposes 10 and 08b.

## Delivery staging: nature-overhaul (v0.10.0)

The visual overhaul redraws Hoy with the shared components of `DESIGN.md` v3.0 and only with data the API already returns, plus the new weight goal (`progress-api`, "Weight goal"). Hoy stays read-only: every card is a link to its tab.

- Daily header: date, greeting and the count of today's sessions, as before.
- Three domain cards, in one row on desktop and stacked on mobile:
  - **Entreno**: ring of the weekly session target (sessions against the target), sessions and strength volume this week, and the streak badge that opens the streak sheet.
  - **Nutrición**: from `GET /nutrition/day`. With a target, a ring with today's kcal against the target, the remaining kcal, and protein, carbs and fat as meters. Without a target, the grams without meters and a quiet link to set one. Without entries today, an empty line and an «Añadir comida» link to Nutrición.
  - **Progreso**: latest weight, the change over 14 days, and a trend sparkline. With a weight goal, the goal line on the sparkline and «Faltan N kg» with a meter, or «Meta alcanzada» in a neutral tone. Without a goal, no goal line or meter.
- Today's sessions below the cards, each linking to its detail. The empty state for a member without sessions stays.

Out of this release: a «Siguiente sesión» card (FitOS has no next-routine concept and no estimated duration; it needs a propose of its own), per-day dots of the week (the API returns `active_days` only as a number), celebrations, and the other modules of Part 4 that are still not delivered (week strip, weekly pulse, highlights, professional, data status and social cards, layout customization).
