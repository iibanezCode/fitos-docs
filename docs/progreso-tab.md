# Progreso Tab: Content Model

Status: settled for implementation. This defines what the **Progreso** tab contains and how
trends are interpreted. It follows the same method as `docs/hoy-dashboard.md`,
`docs/entreno-tab.md`, and `docs/nutricion-tab.md`.

## Purpose and constraint

Progreso answers "is this moving in the right direction?" for body and training.
Calorie and macro adherence live in the Nutrición tab. It is an interpretation surface,
not a logging surface.

- Read weight and waist trends, and the distance to the weight goal when there is one.
- Read training volume, frequency, and exercise progression.
- Add, edit, or delete a body measurement, and set, edit, or remove the weight goal.
  Those are the only writes in the tab.
- Switch between the two segments, Cuerpo and Entreno. There is no range control
  (08ab D06); the range selector stays in 08c.

Hard constraints:

- No composite wellness or health score.
- No predictions, forecasts, or "you will reach X by Y".
- No medical interpretation, diagnosis, or recommendations.
- No body fat, progress photos, sleep, HRV, readiness, TSS, VO2 max, or calories
  burned. FitOS has no source for them in the MVP.
- At most one optional weight goal per member, with no history. The server computes
  what remains, the progress, and whether it is reached; there are no goal-date
  projections, predictions, or expected-progress bands.
- Every chart has a text summary and an accessible table alternative.
- Numbers are computed server-side from completed, non-deleted records.

## Jobs

1. "Am I losing, maintaining, or gaining weight, and is the trend real or noise?"
2. "Is my waist moving with my weight?"
3. "Am I training enough and lifting more than before?"
4. "Am I hitting my calories and protein, and how often am I actually logging?"
5. "Show me the underlying numbers, not just a line."
6. "My professional needs a summary of my progress within their scope."

## Cross-app patterns

| App | Relevant pattern | Take | Avoid |
| --- | --- | --- | --- |
| Happy Scale / Libra | Smoothed weight trend over noisy daily points, range summaries. | Smoothed trend line plus raw points, text summary, calm framing. | Predictions and goal-date projections. |
| MacroFactor | Trend weight, weekly adherence, expenditure estimates. | Weekly adherence and a clear target comparison. | Adaptive expenditure, coaching, calorie prescriptions. |
| Apple Health | Range selector, chart with summary, highlights, accessible data. | Range control, summary text, and table alternative. | Ring gamification and activity scores. |
| Garmin Connect | Volume, frequency, training status, VO2 max. | Weekly volume and frequency charts. | Training status, load scores, VO2 max, readiness. |
| TrainingPeaks | Planned vs performed, load trends. | Clear planned-vs-actual framing where a target exists. | TSS, CTL/ATL, periodization analytics. |
| Strava | Weekly distance and activity summaries. | Simple weekly aggregation. | Segments, social comparison, kudos. |
| Hevy / Strong | Exercise history, personal records, volume charts. | Exercise selector, top-set progression, records list. | Muscle heatmaps and social feeds. |
| MyFitnessPal / Cronometer | Calorie and macro adherence, weekly averages. | Adherence vs target and logging consistency. | Health scores, streaks, good/bad food framing. |
| WHOOP / Oura | Recovery, strain, readiness. | Nothing; no data source and no clinical claim. | Recovery scores and readiness advice. |

Filter: if a metric requires wearable data, a model that prescribes behavior, or a
composite score with no defined formula, it is not in the MVP.

## Tab structure

```text
┌ Progreso ────────────────────────────────────────────────────────────┐
│ Cuerpo            Entreno                                            │
├ 78,4 kg   −0,6 kg              Meta 77,0 kg · Faltan 1,4 kg [meter]  │
│ [trend chart with the goal as a dashed line]                         │
│ Historial · Registros                                                │
└──────────────────────────────────────────────────────────────────────┘
```

Cuerpo is selected; one segment is visible at a time. From 1024 px each segment uses two
columns (Cuerpo: weight and goal on the left, waist and history on the right; Entreno:
week, volume and cardio on the left, records and progression on the right); it is still
one segment, not a dashboard.

Segments:

- **Cuerpo**: weight and optional waist trend, the weight goal, measurement history.
  Default.
- **Entreno**: volume, frequency, cardio, exercise selector, records.

Nutrición is not a segment: it has its own tab. There is no shared range button
(08ab D06): Cuerpo covers the last 90 days and Entreno the current week and the last 12
weeks; the range selector stays in 08c.

### Progreso modules

| # | Module | Question | Content | Notes |
| --- | --- | --- | --- | --- |
| 1 | Range control | Over what period? | Superseded by 08ab D06: there is no range control | Cuerpo covers the last 90 days and Entreno the current week and the last 12 weeks |
| 2 | Cross-domain summary | What is the headline? | One sentence from the active domain, no score | Replaced by a domain-specific summary on scroll |
| 3 | Body hero | Where is my weight? | Latest weight, change of the trend over the last 90 days, trend direction | Only when measurements exist |
| 4 | Weight chart | Is the trend real? | Raw points plus smoothed trend; the weight goal as a dashed, labelled line when there is one | Text summary and table |
| 5 | Waist chart | Is my waist moving? | Separate chart in cm when at least three measurements exist | Never a dual axis with kg |
| 6 | Measurement history | What did I record? | Date, weight, waist, source, edit/delete | Add measurement action |
| 7 | Training summary | Am I training enough? | Sessions, active days, volume or duration | Depends on the week's mix |
| 8 | Volume chart | How is volume trending? | Bars by week or day, text summary | Hide with fewer than two points |
| 9 | Exercise progression | Am I lifting more? | Exercise selector, top-set weight and volume per session | No estimated 1RM |
| 10 | Records | What are my best sets? | Heaviest completed set per exercise, best session volume, and longest training streak | Compact section; computed, not stored; no badges |
| 11 | Nutrition summary | Am I hitting the target? | Not in Progreso: Nutrición has its own tab | — |
| 12 | Adherence chart | Which days were on target? | Not in Progreso: Nutrición has its own tab | — |
| 13 | Logging consistency | How often do I log? | Not in Progreso: Nutrición has its own tab | — |
| 14 | Empty state | What if there is nothing? | Explanation plus record weight or view training | Per segment |
| 15 | Weight goal | How far am I from my goal? | Goal, remaining kilograms and a meter from the start to the goal, or «Meta alcanzada»; set, edit or remove in a sheet | Cuerpo only; computed by the server |

## Segments in detail

### Cuerpo

- Hero: latest weight, change of the trend over the last 90 days, and trend direction.
- Weight chart: raw measurement points plus a smoothed trend. Show the trend only when
  there are enough points; otherwise show the points and "Sin tendencia todavía". With a
  weight goal, the goal is a dashed line labelled "Meta 77,0 kg"; the text summary names
  the goal too, so color is not the only channel.
- Weight goal card: with a goal, the goal value, «Faltan 2,3 kg» and a meter that runs
  from the start (the weight stored when the goal was set, with its date) to the goal; at
  the goal, «Meta alcanzada» in a neutral tone, with no celebration. Without a goal,
  "Sin meta de peso" and «Fijar meta», which appears only when the member has at least
  one measurement. The remaining kilograms, the progress and the reached state come from
  `goal` of `GET /progress/body`; the web does not compute them.
- Goal sheet: a bottom sheet on mobile and a centered dialog on desktop, like the
  measurement sheet. It sets, edits, or removes the goal, in the member's unit, from
  20,0 to 500,0 kg with one decimal. Setting a goal stores the latest weight as the
  start; editing the goal keeps the start; only removing it and setting a new one takes
  the latest weight as the new start. Removing needs no other step and deletes no
  measurement.
- Waist: separate chart in cm only when at least three measurements exist in the range;
  otherwise waist stays in the history table. Never plot kg and cm on one axis.
- Measurement history: date, weight, optional waist, source badge, edit and delete. One
  measurement per date; each edit or delete writes an audit entry.
- Add measurement: date (default today, no future dates), weight required, waist
  optional, note optional.
- Imported measurements are editable and keep their source badge, following the same
  revert rule as sessions and meals.
- Empty: "Registra tu primer peso" with a measurement action and a secondary import
  link.

### Entreno

- Summary: the sessions of both kinds and the strength volume of the current week, with
  the member's weekly target as read-only context. The active days appear only in the
  week summary of Entreno and in Hoy, not here.
- Volume chart: weekly bars of strength volume only. It never switches to duration or
  distance; cardio sits in its own Cardio block (sessions, duration and distance per
  week).
- Frequency: sessions per week, with the member's weekly target as context. The target
  comes from Entreno: member-set, default 3 sessions per week, and read-only here.
- Exercise progression: choose a canonical exercise; chart the top completed set
  weight per session and the session volume. Show the latest sets and the best set.
- Records: heaviest completed set per exercise, with reps as context. No estimated
  1RM. Records are computed from completed, non-deleted sessions.
- Imported sessions are included and source-badged; the chart can show a source note
  when the range mixes imports and manual logs.
- Empty: "Aún no hay entrenos en este periodo" with a route to Entreno.

### Nutrición

Not a Progreso segment any more: Nutrición has its own tab. The rules below are kept as
the content model for nutrition adherence.

- Summary: average kcal and macros over logged days, compared with the active target.
  Show the number of logged days next to the average.
- Adherence chart: daily kcal bars with the target line that was active on each day.
  Macro adherence can be shown as three compact rows, not three more charts.
- Logging consistency: days with at least one entry / days in the range. This is shown
  separately and never folded into an adherence percentage.
- Missing days are "sin registro", not zero. Averages use logged days only and state
  the denominator.
- No good/bad labels. Use neutral terms: "dentro del objetivo", "por encima", "por
  debajo", "sin registro".
- Empty: "Aún no hay datos de nutrición" with a route to Nutrición.

## Data rules

- **Weight:** stored in kg with one decimal and displayed in the member's kg/lb
  preference. The latest measurement is the most recent non-deleted date, not the most
  recently created row.
- **Trend:** a 7-day moving average when at least three points exist in the window;
  otherwise extend to 14 days; otherwise show no trend. Never draw a trend from two
  points. State the method in plain language. This smoothed line belongs to Progreso;
  the Hoy weight tile shows a simple 14-day delta and must not be described as the same
  calculation.
- **Waist:** cm with one decimal, charted separately from weight. Waist stays cm even
  when weight is displayed in lb.
- **Volume:** sum of `weight × reps` for completed strength sets, as defined in the
  training model. Cardio never adds volume; it has its own Cardio block.
- **Frequency:** completed sessions and distinct active days in the selected range.
  Weeks are Monday–Sunday in the member's timezone.
- **Exercise progression:** per canonical exercise, the top completed set by weight
  per session, with reps shown as context, plus session volume. No estimated 1RM.
- **Records:** heaviest completed set for an exercise; computed at read time.
  Ties are broken by reps, then date.
- **Nutrition averages:** mean over days with at least one entry; the UI states the
  denominator. Missing days are never treated as zero.
- **Adherence:** each day is compared with the target active on that day. A day without
  a target is "sin objetivo", not a failure.
- **Logging consistency:** distinct days with at least one nutrition entry divided by
  days in the range.
- **Weight goal:** one optional value per member, with no history, stored in kg with one
  decimal and shown in the member's unit. The current weight is the last trend value, or
  the latest weight without a trend. Remaining kilograms, progress from the start to the
  goal, and the reached state are computed by the server (`progress-api`, "Weight
  goal"). No projected date, prediction, or expected-progress band.
- **Range:** superseded by 08ab D06; there is no range control and the range stays in
  08c. The original rule: 7, 30, or 90 days ending today in the member's timezone. Future dates are
  excluded. Start at 7 days; enable 30 days when the domain has at least 30 days of
  history and 90 days when it has at least 90. Once the 30-day range is available, it
  becomes the default for that domain; the member can still choose 7 days.
- **Sources:** every measurement, session, and meal keeps its source. Mixed-source
  ranges show a source note; no record is silently relabeled as manual.
- **Deletion and revert:** deleting a record or reverting a batch recalculates every
  affected chart and summary. Edited imported records survive revert and are reported.
- **Professional visibility:** `progress` shows body and trend summaries; `training`
  shows training charts; `nutrition` shows nutrition charts. A professional never sees
  a domain without its grant.

## Mobile behavior

- Segment selector (Cuerpo / Entreno) is the screen's only segmented control, at the
  top; one chart visible at a time.
- No range button (08ab D06; the range selector stays in 08c).
- Each chart has a short text summary above it and a "Ver datos" table below.
- Touching or hovering a chart shows the value and date in a floating label; the arrow
  keys move the point and Escape hides it. Lines draw and bars grow on entry only
  without `prefers-reduced-motion`.
- Add measurement and the weight goal use a bottom sheet with a numeric keypad.
- Tables become stacked definition rows; never require horizontal scrolling.
- Add measurement uses a bottom sheet with a numeric keypad and date picker.
- Exercise selector is a full-screen searchable list.

## States and errors

- Loading skeletons match the chart layout.
- Empty states are per segment and never show a blank chart.
- Insufficient data states explain what is needed: "Se necesitan al menos 3 registros
  para mostrar una tendencia".
- Deleted records disappear from charts; a stale detail page shows "no disponible".
- Error states keep the selected segment and offer retry.

## Out of scope

- Body fat percentage, muscle mass, progress photos, and body diagrams.
- More than one weight goal, a goal history, and goal-date projections.
- Predictions, forecasts, and "expected progress" bands.
- A range selector on the charts (08c).
- Celebrations when a goal is reached.
- Health, wellness, readiness, recovery, or nutrition scores.
- Sleep, HRV, resting heart rate, steps, VO2 max, TSS, CTL/ATL, and calories burned.
- Medical interpretation or recommendations.
- Social comparison, leaderboards, and shared progress beyond the allowlisted streak.
- AI-generated insights. The assistant is a separate screen and uses the same
  authorized data.
- Export from this tab; export lives in Ajustes.

## Decisions

Confirmed:

- Two segments: Cuerpo and Entreno. Nutrición has its own tab.
- No range selector: Cuerpo summarizes the last 90 days and Entreno the current week
  and the last 12 weeks.
- Weekly volume is the first training metric and is strength only; it never switches
  to duration or distance. Cardio has its own block.
- Nutrition averages use logged days only, with logging consistency shown separately.
- Body measurements and the weight goal are the only writes in the tab.
- Weekly training target is the one defined in Entreno: member-set, default 3 sessions
  per week, edited in Entreno, and read-only here.
- Trend is a 7-day moving average with a 14-day fallback when there are too few points;
  no linear regression in the MVP.
- One optional weight goal per member (nature-overhaul), with no history, set from
  Progreso > Cuerpo; the server computes remaining kilograms, progress, and reached. No
  goal-date projections, predictions, or expected-progress bands.
- No estimated 1RM; progression uses actual top-set weight and volume.
- Missing nutrition days are not zero.
- Waist is charted separately when at least three measurements exist in the range;
  otherwise it stays in the history table.
- Records are a compact section: heaviest completed set per exercise, best session
  volume, and longest training streak. No badges and no estimated 1RM.
- Measurements support add, edit, and delete in Progreso, one per date, with an audit
  entry per change.

Resolved details:

1. **Waist chart:** resolved. Chart waist separately when at least three measurements
   exist in the range; otherwise keep it in the history table.
2. **Records list:** resolved. Compact records section with heaviest completed set per
   exercise, best session volume, and longest training streak. No estimated 1RM, no
   achievement badges.
3. **Measurement editing:** resolved. Add, edit, and delete in Progreso, one measurement
   per date, with an audit entry per change.
4. **Range expansion:** superseded by 08ab D06; the range stays in 08c. Originally: 30
   days becomes the default as soon as it unlocks, and 90 days follows the same rule.
   The member can always switch manually.
