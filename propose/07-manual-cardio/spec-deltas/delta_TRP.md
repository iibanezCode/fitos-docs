# TRP — Training progress

## TRP

### TRP-R06 · Cardio in the target, days and streak
- **Delta:** new
- **Statement:** A cardio session MUST count as a session in the weekly target, in the active days and in the training streak exactly as a strength session does, and MUST NOT create volume, records, new records or exercise progression; the exercise selector and the weekly volume of Progreso MUST stay strength only and MUST NOT switch to duration or distance for any range.

#### TRP-022 · Cardio sessions reach the weekly target
- **Delta:** new
- **Requirement:** TRP-R06
- **Type:** Success
- **Priority:** High
- **Given** a complete week with the default target of 3 holding one strength session and two cardio sessions
- **When** the member reads the training progress
- **Then** the week is met and the streak is 1 current and 1 best week
- **Verification:** Backend: Automated

#### TRP-023 · Deleting a cardio session recomputes the streak
- **Delta:** new
- **Requirement:** TRP-R06
- **Type:** Success
- **Given** the complete week above with a streak of 1
- **When** the member deletes one cardio session and reads the training progress again
- **Then** the week is not met and both streak numbers are 0
- **Verification:** Backend: Automated

#### TRP-024 · Cardio days are active days
- **Delta:** new
- **Requirement:** TRP-R06
- **Type:** Success
- **Given** this week a strength session and a cardio session on Monday and a cardio session on Wednesday
- **When** the member reads the training progress on Friday
- **Then** the sessions are 3, the active days are 2 and the volume comes only from the strength session
- **Verification:** Backend: Automated

#### TRP-025 · Cardio makes no records and no progression
- **Delta:** new
- **Requirement:** TRP-R06
- **Type:** Success
- **Priority:** High
- **Given** a strength session with Press banca 80 kg for 5 and a finished cardio session with Correr
- **When** the member reads the records and the progression and finishes another cardio session
- **Then** the records hold only Press banca, the best session is the strength one, the finish summary of the cardio session has no new_records and Correr has no record or point
- **Verification:** Backend: Automated

#### TRP-026 · The exercise selector lists only strength exercises
- **Delta:** new
- **Requirement:** TRP-R06
- **Type:** Success
- **Given** a member with completed sets of Press banca and cardio entries of Correr in the last 12 weeks
- **When** the member lists the exercises with progress and asks for the progression of Correr
- **Then** the list holds Press banca and not Correr, and the progression of Correr answers 404
- **Verification:** Backend: Automated

#### TRP-027 · The weekly volume does not switch for a cardio week
- **Delta:** new
- **Requirement:** TRP-R06
- **Type:** Success
- **Priority:** High
- **Given** the last 12 weeks where eight weeks have only cardio sessions and four have strength sessions with volume
- **When** the member reads the weekly volume
- **Then** the twelve weeks are as before cardio existed, the cardio-only weeks have 0 sessions and 0 kg, the strength weeks keep their figures and no field changes to duration or distance
- **Verification:** Backend: Automated

#### TRP-028 · Progreso does not switch the volume for a mostly cardio range
- **Delta:** new
- **Requirement:** TRP-R06
- **Type:** Success
- **Priority:** High
- **Given** Progreso Entreno where most sessions of the last 12 weeks are cardio
- **When** the member reads the weekly volume chart, its summary and the exercise selector
- **Then** the volume bars and their text summary describe strength only and say nothing about a switch, the selector lists strength exercises only and the cardio sits only in the Cardio block
- **Verification:** Web: Automated

#### TRP-029 · The week summary counts cardio sessions
- **Delta:** new
- **Requirement:** TRP-R06
- **Type:** Success
- **Given** a week with a strength session of 1000 kg and a cardio session
- **When** the member opens the Entreno week summary and Progreso
- **Then** the sessions show 2 against the target, the active days count both, the volume shows 1000 kg and the cardio adds nothing to it
- **Verification:** Web: Automated

### TRP-R07 · Cardio block in Progreso
- **Delta:** new
- **Statement:** The Entreno segment of Progreso MUST show a Cardio block with the sessions, duration and distance per week of the last 12 weeks as bars with a text summary and a table alternative, with «Sin registro» for a missing figure and never zero, an explanatory empty state with the action Registrar cardio when there is no cardio, and no records or progression for cardio; the backend MUST provide the figures with null for what is missing.

#### TRP-030 · The cardio figures cover twelve weeks
- **Delta:** new
- **Requirement:** TRP-R07
- **Type:** Success
- **Priority:** High
- **Given** in one week two cardio sessions of 1800 s with 5 km and 1800 s with 3 km, in another week one of 2700 s with no distance, and no cardio in the other weeks
- **When** the member reads the cardio progress
- **Then** the response has twelve weeks ascending, the first week has 2 sessions, 3600 s and 8.00 km, the second has 1 session, 2700 s and distance null, the other weeks have 0 sessions and null duration and distance, and the totals are 3 sessions, 6300 s and 8.00 km
- **Verification:** Backend: Automated

#### TRP-031 · Without cardio the figures are missing and not zero
- **Delta:** new
- **Requirement:** TRP-R07
- **Type:** Success
- **Given** a member with strength sessions and no cardio session
- **When** the member reads the cardio progress
- **Then** the twelve weeks have 0 sessions and null duration and distance, and the totals are 0 sessions with null duration and distance
- **Verification:** Backend: Automated

#### TRP-032 · The Cardio block draws bars with a summary and a table
- **Delta:** new
- **Requirement:** TRP-R07
- **Type:** Success
- **Priority:** High
- **Given** Progreso Entreno with cardio sessions in three of the last 12 weeks, one without distance
- **When** the member opens the segment
- **Then** the Cardio block shows bars of the duration per week, a text summary such as «Últimas 12 semanas: 3 sesiones, 1 h 45 min y 8,00 km» and a table with Semana, Sesiones, Duración and Distancia where the missing distance reads «Sin registro»
- **Verification:** Web: Automated

#### TRP-033 · The Cardio block explains itself without cardio
- **Delta:** new
- **Requirement:** TRP-R07
- **Type:** Success
- **Given** Progreso Entreno for a member with no cardio session
- **When** the member opens the segment
- **Then** the Cardio block says «Aún no has registrado cardio», offers Registrar cardio, draws no chart and shows no zero
- **Verification:** Web: Automated

#### TRP-034 · The Cardio block works at three widths
- **Delta:** new
- **Requirement:** TRP-R07
- **Type:** Success
- **Given** a member with cardio sessions
- **When** the member opens Progreso Entreno at 1280, 768 and 390 px in light and dark and at 200% zoom
- **Then** the bars, the summary and the table follow the shell patterns and nothing is clipped
- **Verification:** Web: Manual

### TRP-R04 · Exercise progression and weekly volume
- **Delta:** modified
- **Statement:** The backend MUST provide, for the last 12 weeks, the top set and the volume per session of a chosen strength exercise and the strength sessions and volume of each week; the web MUST draw the progression as a line through its points in date order, together with the points, draw the weekly volume as bars, give each chart a text summary and a table alternative, and MUST hide a chart with fewer than two points behind an explanatory empty state.

### TRP-R05 · Entreno in Progreso and the week summary
- **Delta:** modified
- **Statement:** The Entreno week summary MUST show the sessions of both kinds, the strength volume, the active days and the target of the current week with the action Editar objetivo, once the member has a session; the Entreno segment of Progreso MUST show the same figures with the target as read-only context, the records, the exercise progression with a strength exercise selector, the weekly volume bars and the Cardio block.
