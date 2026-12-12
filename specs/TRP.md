# TRP — Training progress

## 4. Functional requirements


### TRP-R01 · Weekly session target
- **Statement:** The member MUST have a weekly session target that is an integer from 1 to 14, 3 by default and never inferred from a routine; a change MUST apply from the next Monday in the member's timezone, the current week MUST keep the target it started with and past weeks MUST never be re-evaluated; the member MUST edit it from the week summary in Entreno, which MUST say when the change applies, and Progreso and Hoy MUST show it read-only.
- **Evidence** (internal):
  - fitos-backend@dab6fc2be91f7a705df45c50c917e527cf5f8c76 app/progress/target.py:52 · change
  - fitos-web@d00b033da6b4304e3e4d8f769782ffd172f9a334 app/progress/TargetSheet.tsx:5 · TargetSheet



#### TRP-001 · The target is 3 by default
- **Type:** Success
- **Given** a member who never set a target
- **When** the member reads the target
- **Then** the target is 3 and there is no pending change
- **Verification:** Backend: Automated


#### TRP-002 · A new target applies from the next Monday
- **Type:** Success
- **Priority:** High
- **Given** a member with the default target in the middle of a week
- **When** the member sets 4 and then sets 5 before that Monday
- **Then** each answer is 200 with the current target still 3 and the pending change holding the last value and the date of the next Monday, and from that Monday the current target is 5
- **Verification:** Backend: Automated


#### TRP-003 · An invalid target is rejected
- **Type:** Failure
- **Given** a signed-in member
- **When** the member sets 0, 15, 2.5 or no value
- **Then** the response is 422 invalid_target and the target is unchanged
- **Verification:** Backend: Automated


#### TRP-004 · Past weeks keep the target they had
- **Type:** Success
- **Given** three complete weeks of three sessions each under the default target and then a change to 4 that has taken effect
- **When** the member reads the training progress
- **Then** the three earlier weeks still count as met and the weeks after the change need four sessions
- **Verification:** Backend: Automated

### TRP-R02 · Weekly training streak
- **Statement:** The training streak MUST be the number of consecutive complete Monday-to-Sunday weeks, in the member's timezone, whose sessions reached that week's target, with no grace week; the current week MUST NOT count and its progress MUST show separately; deleting a session, changing the timezone or changing the target MUST recompute it at the next read; the streak MUST be shown as a metric with its rule, not as a reward, with no flame or countdown.
- **Evidence** (internal):
  - fitos-backend@dab6fc2be91f7a705df45c50c917e527cf5f8c76 app/progress/streak.py:24 · streak
  - fitos-web@d00b033da6b4304e3e4d8f769782ffd172f9a334 app/hoy/StreakSheet.tsx:6 · StreakSheet



#### TRP-005 · The streak counts consecutive met weeks
- **Type:** Success
- **Priority:** High
- **Given** a target of 3, three complete weeks with 3, 4 and 3 sessions and a current week with 1 session
- **When** the member reads the training progress
- **Then** the current streak is 3 weeks, the best is 3 and the current week reports 1 session against a target of 3 without counting
- **Verification:** Backend: Automated


#### TRP-006 · The current week never counts
- **Type:** Success
- **Given** a streak of 3 weeks and a current week that already has 3 sessions
- **When** the member reads the training progress
- **Then** the current streak is still 3 until the week is complete
- **Verification:** Backend: Automated


#### TRP-007 · A missed week resets the streak
- **Type:** Success
- **Given** four complete weeks of 3, 3, 2 and 3 sessions under a target of 3
- **When** the member reads the training progress
- **Then** the current streak is 1 week and the best is 2
- **Verification:** Backend: Automated


#### TRP-008 · Deleting a session recomputes the streak
- **Type:** Success
- **Given** a current streak of 3 complete weeks of 3 sessions
- **When** the member deletes one session of the oldest of those weeks and reads the training progress again
- **Then** the current streak is 2 and the best is 2
- **Verification:** Backend: Automated


#### TRP-009 · A timezone change recomputes the streak
- **Type:** Success
- **Given** a complete week of three sessions where one started on Sunday 23:30 in Europe/Madrid
- **When** the member changes the timezone to Europe/Helsinki
- **Then** that session counts in the following week, the first week has two sessions and no longer meets a target of 3
- **Verification:** Backend: Automated

### TRP-R03 · Records
- **Statement:** Records MUST be computed when read from completed sets of load above zero in non-deleted finished sessions: the heaviest set per exercise with ties going to more reps and then to the earlier date, the finished session with the highest volume and the longest streak, with no estimated one-rep max and no badges; finishing a session MUST report the exercises whose record it beats against earlier sessions only, and never the first time an exercise is done.
- **Evidence** (internal):
  - fitos-backend@dab6fc2be91f7a705df45c50c917e527cf5f8c76 app/progress/records.py:65 · records
  - fitos-backend@dab6fc2be91f7a705df45c50c917e527cf5f8c76 app/progress/records.py:145 · new_records
  - fitos-web@d00b033da6b4304e3e4d8f769782ffd172f9a334 app/progress/Records.tsx:10 · Records



#### TRP-010 · The record is the heaviest set per exercise
- **Type:** Success
- **Priority:** High
- **Given** completed sets of 100 kg for 5 reps, 100 kg for 8 reps and 90 kg for 10 reps in different sessions, and a pending set of 120 kg
- **When** the member reads the records
- **Then** the exercise record is 100 kg for 8 reps and the pending set is ignored, and with two equal sets the earlier date wins
- **Verification:** Backend: Automated


#### TRP-011 · The best session is the one with the highest volume
- **Type:** Success
- **Given** finished sessions of 8,000, 10,500 and 9,000 kg of volume
- **When** the member reads the records
- **Then** the best session is the one of 10,500 kg and the longest streak equals the best streak
- **Verification:** Backend: Automated


#### TRP-012 · Zero-load sets make no record
- **Type:** Success
- **Given** an exercise whose completed sets all have a load of zero
- **When** the member reads the records
- **Then** the exercise has no record
- **Verification:** Backend: Automated


#### TRP-013 · Deleting the record session falls back
- **Type:** Success
- **Priority:** High
- **Given** a record set in the newest session of an exercise and a lighter set in an older one
- **When** the member deletes the newest session
- **Then** the record becomes the heaviest set that remains
- **Verification:** Backend: Automated


#### TRP-014 · Finishing reports the records it beats
- **Type:** Success
- **Priority:** High
- **Given** an earlier session with a best set of 100 kg for 5 reps and a draft with 102.5 kg for 5 reps and a first-time exercise with a completed set
- **When** the member finishes the draft
- **Then** the summary lists the exercise beaten with 102.5 kg for 5 reps, does not list the first-time exercise, and the logger shows the records in the finish summary
- **Verification:** Backend: Automated · Web: Automated

### TRP-R04 · Exercise progression and weekly volume
- **Statement:** The backend MUST provide, for the last 12 weeks, the top set and the volume per session of a chosen strength exercise and the strength sessions and volume of each week; the web MUST draw the progression as a line through its points in date order, together with the points, draw the weekly volume as bars, give each chart a text summary and a table alternative, and MUST hide a chart with fewer than two points behind an explanatory empty state.
- **Evidence** (internal):
  - fitos-backend@dab6fc2be91f7a705df45c50c917e527cf5f8c76 app/progress/records.py:105 · exercise_progression
  - fitos-backend@dab6fc2be91f7a705df45c50c917e527cf5f8c76 app/progress/records.py:127 · weekly_volume
  - fitos-web@d00b033da6b4304e3e4d8f769782ffd172f9a334 app/progress/ExerciseProgression.tsx:18 · ExerciseProgression
  - fitos-web@d00b033da6b4304e3e4d8f769782ffd172f9a334 app/progress/WeeklyVolume.tsx:13 · WeeklyVolume

#### TRP-015 · An exercise shows its top set and volume per session
- **Type:** Success
- **Given** three sessions of an exercise over the last weeks and one older than 12 weeks
- **When** the member reads the exercise progression
- **Then** it holds three points in date order, each with its top weight and reps and the exercise volume of that session, and the older session is left out
- **Verification:** Backend: Automated


#### TRP-016 · Weekly volume covers twelve weeks
- **Type:** Success
- **Given** sessions in some of the last 12 weeks and a week without any
- **When** the member reads the weekly volume
- **Then** it lists 12 weeks ending with the current one, each with its sessions and volume, and the empty week shows 0 sessions and 0 kg
- **Verification:** Backend: Automated


#### TRP-019 · A chart without enough data explains itself
- **Type:** Success
- **Given** a member whose chosen exercise has one point and whose weeks hold sessions in only one week
- **When** the member opens the Entreno segment
- **Then** the progression and the volume bars are replaced by a short explanation and their tables stay available
- **Verification:** Web: Automated


#### TRP-021 · The progression is drawn as a line
- **Type:** Success
- **Given** a member with sessions of an exercise on three different dates, and another with a single session
- **When** each opens the progression of that exercise
- **Then** the first sees a line through the three points in date order together with the points, and the second sees the explanation instead of a chart
- **Verification:** Web: Automated

### TRP-R05 · Entreno in Progreso and the week summary
- **Statement:** The Entreno week summary MUST show the sessions of both kinds, the strength volume, the active days and the target of the current week with the action Editar objetivo, once the member has a session; the Entreno segment of Progreso MUST show the sessions of both kinds, the strength volume and the target as read-only context but not the active days, which only the week summary shows, the records, the exercise progression with a strength exercise selector, the weekly volume bars and the Cardio block.
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/progress/WeekSummary.tsx:15 · WeekSummary
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/progress/WeekProgress.tsx:15 · WeekProgress

#### TRP-017 · The week summary lets the member edit the target
- **Type:** Success
- **Priority:** High
- **Given** a member with a session this week
- **When** the member opens Entreno, chooses Editar objetivo and saves 4
- **Then** the week summary shows the sessions, the volume, the active days and the current target, the sheet says that the change applies from the next Monday, and after saving the pending target is shown
- **Verification:** Web: Automated · Web: Manual


#### TRP-018 · The Entreno segment shows records, progression and volume
- **Type:** Success
- **Priority:** High
- **Given** a member with several weeks of sessions
- **When** the member opens Progreso and selects Entreno
- **Then** the segment shows the sessions, the volume and the read-only target of the week, the records list, the exercise progression with a selector and the weekly volume bars, each chart with a text summary and a table
- **Verification:** Web: Automated

#### TRP-020 · Entreno in Progreso works at three widths
- **Type:** Success
- **Given** a member with sessions
- **When** the member opens the week summary, the target sheet and the Entreno segment at 1280, 768, 640, 390 and 360 px in light and dark
- **Then** the layout follows the shell patterns, the actions are reachable on mobile, the axis labels of the volume and progression charts read in full inside their charts («1 h 40 min», «30.589», «15.294,5») and nothing is clipped
- **Verification:** Web: Manual

### TRP-R06 · Cardio in the target, days and streak
- **Statement:** A cardio session MUST count as a session in the weekly target, in the active days and in the training streak exactly as a strength session does, and MUST NOT create volume, records, new records or exercise progression; the exercise selector and the weekly volume of Progreso MUST stay strength only and MUST NOT switch to duration or distance.
- **Evidence** (internal):
  - fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/progress/streak.py:13 · local_days
  - fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/progress/records.py:128 · weekly_volume

#### TRP-022 · Cardio sessions reach the weekly target
- **Type:** Success
- **Priority:** High
- **Given** a complete week with the default target of 3 holding one strength session and two cardio sessions
- **When** the member reads the training progress
- **Then** the week is met and the streak is 1 current and 1 best week
- **Verification:** Backend: Automated


#### TRP-023 · Deleting a cardio session recomputes the streak
- **Type:** Success
- **Given** the complete week above with a streak of 1
- **When** the member deletes one cardio session and reads the training progress again
- **Then** the week is not met and both streak numbers are 0
- **Verification:** Backend: Automated


#### TRP-024 · Cardio days are active days
- **Type:** Success
- **Given** this week a strength session and a cardio session on Monday and a cardio session on Wednesday
- **When** the member reads the training progress on Friday
- **Then** the sessions are 3, the active days are 2 and the volume comes only from the strength session
- **Verification:** Backend: Automated


#### TRP-025 · Cardio makes no records and no progression
- **Type:** Success
- **Priority:** High
- **Given** a strength session with Press banca 80 kg for 5 and a finished cardio session with Correr
- **When** the member reads the records and the progression and finishes another cardio session
- **Then** the records hold only Press banca, the best session is the strength one, the finish summary of the cardio session has no new_records and Correr has no record or point
- **Verification:** Backend: Automated


#### TRP-026 · The exercise selector lists only strength exercises
- **Type:** Success
- **Given** a member with completed sets of Press banca and cardio entries of Correr in the last 12 weeks
- **When** the member lists the exercises with progress and asks for the progression of Correr
- **Then** the list holds Press banca and not Correr, and the progression of Correr answers 404
- **Verification:** Backend: Automated


#### TRP-027 · The weekly volume does not switch for a cardio week
- **Type:** Success
- **Priority:** High
- **Given** the last 12 weeks where eight weeks have only cardio sessions and four have strength sessions with volume
- **When** the member reads the weekly volume
- **Then** the twelve weeks are as before cardio existed, the cardio-only weeks have 0 sessions and 0 kg, the strength weeks keep their figures and no field changes to duration or distance
- **Verification:** Backend: Automated


#### TRP-028 · The weekly volume stays strength only when most sessions are cardio
- **Type:** Success
- **Priority:** High
- **Given** Progreso Entreno where most sessions of the last 12 weeks are cardio
- **When** the member reads the weekly volume chart, its summary and the exercise selector
- **Then** the volume bars and their text summary describe strength only and say nothing about a switch, the selector lists strength exercises only and the cardio sits only in the Cardio block
- **Verification:** Web: Automated

#### TRP-029 · The week summary counts cardio sessions
- **Type:** Success
- **Given** a week with a strength session of 1000 kg and a cardio session
- **When** the member opens the Entreno week summary and Progreso
- **Then** the Entreno week summary shows 2 sessions against the target, the active days count both and the volume shows 1000 kg, and Progreso Entreno shows the same 2 sessions and the 1000 kg with the target read-only and without active days, so the cardio adds nothing to the volume
- **Verification:** Web: Automated

### TRP-R07 · Cardio block in Progreso
- **Statement:** The Entreno segment of Progreso MUST show a Cardio block with the sessions, duration and distance per week of the last 12 weeks as bars with a text summary and a table alternative, with «Sin registro» for a missing figure and never zero, an explanatory empty state with the action Registrar cardio when there is no cardio, and no records or progression for cardio; the backend MUST provide the figures with null for what is missing.
- **Evidence** (internal):
  - fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/progress/cardio.py:18 · cardio_progress
  - fitos-web@7bd82e73bd49fe25e8aab4d21a616444ae587e33 app/progress/CardioProgress.tsx:15 · CardioProgress


#### TRP-030 · The cardio figures cover twelve weeks
- **Type:** Success
- **Priority:** High
- **Given** in one week two cardio sessions of 1800 s with 5 km and 1800 s with 3 km, in another week one of 2700 s with no distance, and no cardio in the other weeks
- **When** the member reads the cardio progress
- **Then** the response has twelve weeks ascending, the first week has 2 sessions, 3600 s and 8.00 km, the second has 1 session, 2700 s and distance null, the other weeks have 0 sessions and null duration and distance, and the totals are 3 sessions, 6300 s and 8.00 km
- **Verification:** Backend: Automated


#### TRP-031 · Without cardio the figures are missing and not zero
- **Type:** Success
- **Given** a member with strength sessions and no cardio session
- **When** the member reads the cardio progress
- **Then** the twelve weeks have 0 sessions and null duration and distance, and the totals are 0 sessions with null duration and distance
- **Verification:** Backend: Automated


#### TRP-032 · The Cardio block draws bars with a summary and a table
- **Type:** Success
- **Priority:** High
- **Given** Progreso Entreno with cardio sessions in three of the last 12 weeks, one without distance
- **When** the member opens the segment
- **Then** the Cardio block shows bars of the duration per week, a text summary such as «Últimas 12 semanas: 3 sesiones, 1 h 45 min y 8,00 km» and a table with Semana, Sesiones, Duración and Distancia where the missing distance reads «Sin registro»
- **Verification:** Web: Automated


#### TRP-033 · The Cardio block explains itself without cardio
- **Type:** Success
- **Given** Progreso Entreno for a member with no cardio session
- **When** the member opens the segment
- **Then** the Cardio block says «Aún no has registrado cardio», offers Registrar cardio, draws no chart and shows no zero
- **Verification:** Web: Automated


#### TRP-034 · The Cardio block works at three widths
- **Type:** Success
- **Given** a member with cardio sessions of more than one hour a week
- **When** the member opens Progreso Entreno at 1280, 768, 640, 390 and 360 px in light and dark and at 200% zoom
- **Then** the bars, the summary and the table follow the shell patterns, the axis labels read in full («1 h 40 min», «30.589») inside the chart at 640, 390 and 360 px, none starts to the left of its chart, they stay legible, and nothing is clipped
- **Verification:** Web: Manual

## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.7.0 | v0.7.0 | Delivery | TRP-001, TRP-002, TRP-003, TRP-004, TRP-005, TRP-006, TRP-007, TRP-008, TRP-009, TRP-010, TRP-011, TRP-012, TRP-013, TRP-014, TRP-015, TRP-016, TRP-017, TRP-018, TRP-019, TRP-020, TRP-R01, TRP-R02, TRP-R03, TRP-R04, TRP-R05 |
| v0.7.1 | v0.7.1 | Delivery | TRP-021, TRP-R04 |
| v0.9.0 | v0.9.0 | Delivery | TRP-022, TRP-023, TRP-024, TRP-025, TRP-026, TRP-027, TRP-028, TRP-029, TRP-030, TRP-031, TRP-032, TRP-033, TRP-034, TRP-R04, TRP-R05, TRP-R06, TRP-R07 |
| v0.9.1 | v0.9.1 | Delivery | TRP-020, TRP-034 |
| v0.9.2 | v0.9.2 | Delivery | TRP-018, TRP-028, TRP-029, TRP-R05, TRP-R06 |
