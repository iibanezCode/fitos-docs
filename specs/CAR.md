# CAR — Cardio

## 4. Functional requirements


### CAR-R01 · Cardio data model and migration
- **Statement:** The migration MUST keep every existing exercise, routine, session and draft unchanged and MUST make the model able to hold cardio exercises, cardio routines with duration and distance targets, and cardio sessions and drafts with ordered entries that carry a duration, an optional distance, optional average heart rate, optional notes and the start of a running timer, without storing a pace; the downgrade MUST be refused without changing data while cardio data exists.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d alembic/versions/0021_cardio.py:34 · upgrade



#### CAR-001 · The migration keeps existing data and prepares cardio
- **Type:** Success
- **Priority:** High
- **Given** a database at revision 0020 with a member, the seeded catalog, a strength routine, a finished strength session, a strength draft and a custom strength exercise
- **When** the migration to revision 0021 runs
- **Then** every existing row is unchanged and reads as strength, the six cardio exercises exist with the kind cardio and their stable slugs, a cardio routine with duration and distance targets, a cardio session with two entries and a cardio draft with a running entry can then be stored, and the migration leaves a single Alembic head
- **Verification:** Backend: Automated


#### CAR-002 · The migration can be downgraded and upgraded again
- **Type:** Success
- **Given** a database upgraded to revision 0021 with no cardio data, and another with a cardio exercise of a member, a cardio routine and a cardio session
- **When** the first is downgraded and upgraded again and the second is downgraded
- **Then** the first keeps all its rows through both steps, and the second refuses the downgrade with a message that names the cardio exercises, routines and sessions and keeps every row
- **Verification:** Backend: Automated

### CAR-R02 · Cardio session logged by hand
- **Statement:** A member MUST be able to log a finished cardio session at once, without a draft, with one or more ordered entries of cardio exercises, each with a required duration of 1 minute to 24 hours, an optional distance in kilometers from 0.01 to 1000 with at most two decimals, an optional average heart rate that is an integer from 30 to 250 and optional notes of at most 500 characters; the session MUST take the name given or Cardio <d> <mon>, a start that is at most 30 days in the past and not later than now minus its duration, and MUST not need or change the draft of the member.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/workouts/cardio.py:120 · log_by_hand



#### CAR-003 · A member logs a 5 km run by hand
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member on Friday 11 December 2026 at 10:30 in Europe/Madrid and the catalog exercise Correr
- **When** the member saves one entry with Correr, 1800 seconds, 5 km and an average heart rate of 150, with no name and no start
- **Then** the response is 201 with a session of kind cardio named «Cardio 11 dic» that started at 10:00, a summary with duration 1800 s, distance 5.00 km, 1 entry and a pace of 360 s/km, and the session is the newest in History
- **Verification:** Backend: Automated


#### CAR-004 · A cardio entry can omit the distance
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member and the catalog exercise Elíptica
- **When** the member saves one entry of 2700 seconds with no distance and no heart rate
- **Then** the response is 201 with distance null, pace null and average heart rate null in the summary and the detail, and not zero
- **Verification:** Backend: Automated


#### CAR-005 · A session holds several ordered entries
- **Type:** Success
- **Given** a signed-in member with the exercises Correr and Caminar
- **When** the member saves the entries Correr 1200 s with 3.5 km and Caminar 600 s with no distance
- **Then** the response is 201 with the entries in that order, a duration of 1800 s, a distance of 3.50 km and a pace of 343 s/km, because only the entry with distance is used for the pace
- **Verification:** Backend: Automated


#### CAR-006 · A heart rate out of range is rejected
- **Type:** Failure
- **Priority:** High
- **Given** a signed-in member
- **When** the member saves an entry with the average heart rate 29, 251, 120.5 and then the text alta, and then with 30 and with 250
- **Then** the first four answer 422 invalid_entry for entry 0 with the field avg_hr and the code range, range, not_integer and not_integer, nothing is created, and the last two are accepted
- **Verification:** Backend: Automated


#### CAR-007 · A duration out of range is rejected
- **Type:** Failure
- **Priority:** High
- **Given** a signed-in member
- **When** the member saves an entry with the duration 59 s, 86401 s, 0 s and no duration, and then with 60 s and with 86400 s
- **Then** the first four answer 422 invalid_entry with the field duration_s and the code range, range, range and required, nothing is created, and the last two are accepted
- **Verification:** Backend: Automated


#### CAR-008 · A distance out of range or with too many decimals is rejected
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves an entry with the distance 0, 5.123 and 1000.01, and then with 0.01 and with 1000
- **Then** the first three answer 422 invalid_entry with the field distance_km and the code range, decimals and range, nothing is created, and the last two are accepted
- **Verification:** Backend: Automated


#### CAR-009 · Notes are limited to 500 characters
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves an entry with notes of 501 characters, then of 500 characters and then blank
- **Then** the first answers 422 invalid_entry with the field notes and the code too_long, the second is accepted and the third is accepted with notes null
- **Verification:** Backend: Automated


#### CAR-010 · The start of a session logged by hand is limited
- **Type:** Failure
- **Given** a signed-in member on Friday 11 December 2026 at 10:30 in Europe/Madrid
- **When** the member saves a 30 minute session that starts at 10:15, one that started 31 days ago, and one that started on Wednesday 9 December at 18:00
- **Then** the first, which would end in the future, and the second answer 422 invalid_started_at and the third is accepted with its start on 9 December, so History places it on that day
- **Verification:** Backend: Automated


#### CAR-011 · The name defaults to Cardio and a given name is limited
- **Type:** Success
- **Given** a signed-in member on Friday 11 December 2026
- **When** the member saves sessions with no name, with the name « Rodaje de domingo » and with a name of 81 characters
- **Then** the first is named «Cardio 11 dic», the second «Rodaje de domingo» and the third answers 422 invalid_name
- **Verification:** Backend: Automated


#### CAR-012 · A cardio session accepts only cardio exercises
- **Type:** Failure
- **Priority:** High
- **Given** a member with the strength exercise Press banca, the archived custom cardio exercise Remo en el río, a custom cardio exercise of another member and the catalog exercise Correr
- **When** the member saves an entry with each of them, and a session with no entry
- **Then** the answers are 422 wrong_kind for Press banca, 422 exercise_archived for the archived one, 422 unknown_exercise for the other member's exercise and 422 no_entries for no entry, and nothing is created
- **Verification:** Backend: Automated


#### CAR-013 · Logging by hand does not touch the draft
- **Type:** Success
- **Priority:** High
- **Given** a member with a strength draft at version 3
- **When** the member logs a cardio session by hand
- **Then** the response is 201 and the strength draft is unchanged at version 3
- **Verification:** Backend: Automated

### CAR-R03 · Cardio draft and stopwatch
- **Statement:** A member MUST be able to start a cardio draft, free or from a cardio routine, that follows the draft rules of strength (one draft per member of either kind, version conflicts, discard, resume on another device) and holds ordered entries; the stopwatch of an entry MUST start, pause and resume through actions stamped with the server clock, at most one entry MUST run at a time, the time of a running entry MUST be derived from the server start mark so that it survives closing the tab or changing device, and the duration of an entry that is not running MUST be adjustable by hand.
- **Evidence** (internal):
  - fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/workouts/cardio.py:277 · timer
  - fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/workouts/cardio.py:220 · save_draft



#### CAR-014 · A member starts a free cardio draft
- **Type:** Success
- **Priority:** High
- **Given** a member without a draft who starts on Friday 11 December 2026 at 10:00 in Europe/Madrid
- **When** the member starts a draft with the kind cardio and no routine
- **Then** the response is 201 with a draft of kind cardio, routine_id null, free true, the name «Cardio 11 dic», no entry and no exercise, version 1 and the server time in server_now
- **Verification:** Backend: Automated


#### CAR-015 · A cardio routine starts a draft with its targets
- **Type:** Success
- **Priority:** High
- **Given** a cardio routine named Rodaje suave with Correr targeting 1800 s and 5 km and Caminar targeting 600 s and no distance
- **When** the member starts a session from it
- **Then** the draft has the kind cardio, the name Rodaje suave and two idle entries in that order, the first with the targets 1800 s and 5.00 km and the second with 600 s and no distance target, every duration null and no entry running
- **Verification:** Backend: Automated


#### CAR-016 · A cardio draft saves its entries and name
- **Type:** Success
- **Given** a free cardio draft at version 1 and a draft started from a cardio routine
- **When** the member saves the free draft with a Correr entry with 5 km, a heart rate of 150 and notes, with the name Rodaje de tarde, and saves the routine draft with a name
- **Then** the first answers 200 with version 2, the entry and the new name and a duration still null, and the second answers 422 name_not_editable
- **Verification:** Backend: Automated


#### CAR-017 · The name of a free cardio draft follows the name rules
- **Type:** Failure
- **Given** a free cardio draft
- **When** the member saves it with a blank name and with a name of 81 characters
- **Then** both answer 422 invalid_name and the draft keeps its name and version
- **Verification:** Backend: Automated


#### CAR-018 · A stale save or timer action of a cardio draft conflicts
- **Type:** Failure
- **Priority:** High
- **Given** a cardio draft saved from device B as version 3 while device A holds version 2
- **When** device A saves with base_version 2 and then starts the timer with base_version 2
- **Then** both answer 409 version_conflict with version 3 and the draft is unchanged
- **Verification:** Backend: Automated


#### CAR-019 · The stopwatch starts, pauses and resumes with the server clock
- **Type:** Success
- **Priority:** High
- **Given** a cardio draft with one Correr entry and a clock that shows 10:00:00, 10:12:30, 10:20:00 and 10:30:00
- **When** the member starts the timer at 10:00:00, pauses it at 10:12:30, resumes it at 10:20:00 and pauses it at 10:30:00
- **Then** after each action the draft has version 2, 3, 4 and 5, the entry is running with running_since 10:00:00, then paused with duration 750 s, then running with running_since 10:20:00, then paused with duration 1350 s and running_since null
- **Verification:** Backend: Automated


#### CAR-020 · The time of a running entry comes from the server marks
- **Type:** Success
- **Priority:** High
- **Given** a cardio draft whose entry started running at 10:00:00 on one device
- **When** the member reads the draft from another device at 10:05:00 and finishes it at 10:20:00
- **Then** the read has running_since 10:00:00, server_now 10:05:00 and duration null, so the time shown is 5 minutes whatever the clock of the client, and the finished session holds an entry of 1200 s
- **Verification:** Backend: Automated


#### CAR-021 · Starting another entry pauses the running one
- **Type:** Success
- **Given** a cardio draft with two entries, the first running since 10:00:00
- **When** the member starts the second entry at 10:10:00
- **Then** the first entry is paused with 600 s, the second runs since 10:10:00 and only one entry is running
- **Verification:** Backend: Automated


#### CAR-022 · A timer action that does not apply is rejected
- **Type:** Failure
- **Given** a cardio draft with a never started entry and a running entry, and a strength draft of another member
- **When** the member pauses the never started entry, starts the running entry, resumes the never started entry, acts on entry 5, and the other member starts the timer of the strength draft
- **Then** the first three answer 409 invalid_timer_action with the draft unchanged, the fourth answers 422 invalid_entry_index, the last answers 422 draft_kind_mismatch and no version changes
- **Verification:** Backend: Automated


#### CAR-023 · A running entry keeps its timer when the draft is saved
- **Type:** Success
- **Given** a cardio draft with a running entry and 600 s accumulated
- **When** the member saves the draft with that entry at 5 s and a new distance, then saves it without the entry or with another exercise in it
- **Then** the first save is accepted with the new distance, the duration 600 s and the same running_since, and the others answer 422 timer_running
- **Verification:** Backend: Automated


#### CAR-024 · The duration can be adjusted by hand after stopping
- **Type:** Success
- **Priority:** High
- **Given** a cardio draft whose only entry was paused with 1350 s
- **When** the member saves the entry with 1500 s and finishes the draft
- **Then** the saved draft shows 1500 s and the finished session has a duration of 1500 s
- **Verification:** Backend: Automated

### CAR-R04 · Finishing a cardio session
- **Statement:** Finishing a cardio draft MUST stop any running entry, require at least one entry and a valid duration of at least 1 minute in every entry, create a finished cardio session whose duration is the sum of its entry durations, delete the draft and return a summary with the duration, the total distance or none, the number of entries and the average pace or none; a stale version MUST conflict and keep the draft.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/workouts/cardio.py:310 · finish_draft



#### CAR-025 · Finishing a cardio draft returns the summary
- **Type:** Success
- **Priority:** High
- **Given** a free cardio draft started at 10:00 with a paused Correr entry of 1800 s and 5 km and a Caminar entry running since 10:30:00
- **When** the member finishes it at 10:40:00
- **Then** the response is 201 with a session of kind cardio, the Caminar entry stopped at 600 s, a summary with duration 2400 s, distance 5.00 km, 2 entries and pace 360 s/km, no new_records, no running_since stored and the draft deleted
- **Verification:** Backend: Automated


#### CAR-026 · A cardio draft without a valid entry cannot finish
- **Type:** Failure
- **Priority:** High
- **Given** a cardio draft with no entry, one with an entry of 45 s and one with an entry that has no duration
- **When** the member finishes each
- **Then** the first answers 422 no_entries, the second 422 invalid_entry for entry 0 with the field duration_s and the code range and the third the same with the code required, and the drafts are kept
- **Verification:** Backend: Automated


#### CAR-027 · Finishing a stale cardio draft conflicts
- **Type:** Failure
- **Given** a cardio draft saved as version 3 while a device holds version 2
- **When** that device finishes with base_version 2
- **Then** the response is 409 version_conflict with version 3, no session is created and the draft is unchanged
- **Verification:** Backend: Automated


#### CAR-028 · A cardio draft can be discarded
- **Type:** Success
- **Given** a cardio draft with entries and a running timer
- **When** the member discards it
- **Then** the response is 204 and no draft remains
- **Verification:** Backend: Automated

### CAR-R05 · Derived cardio figures
- **Statement:** The total distance of a cardio session MUST be the sum of the distances of the entries that have one, and none when no entry has one; the average pace in seconds per kilometer MUST be calculated at read time, never stored, as the duration of the entries that have a distance divided by their total distance, rounded to whole seconds, and none without distance; distances MUST be in kilometers whatever the weight unit of the member; a missing figure MUST be none and never zero.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/workouts/cardio.py:28 · pace



#### CAR-029 · The average pace is calculated and not stored
- **Type:** Success
- **Priority:** High
- **Given** a cardio session with the entries Correr 1500 s with 5 km, Caminar 1000 s with 3 km and Elíptica 600 s with no distance
- **When** the member reads it in History and its detail
- **Then** the pace is 300 s/km for the first entry, 333 s/km for the second and null for the third, the session pace is 313 s/km (2500 s over 8 km), the distance is 8.00 km, the duration 3100 s, and no stored column holds a pace
- **Verification:** Backend: Automated


#### CAR-030 · The distance is in kilometers whatever the weight unit
- **Type:** Success
- **Given** a member whose weight unit is pounds with a cardio session of 5 km
- **When** the member reads the session and the cardio figures
- **Then** the distance is 5.00 in kilometers in every response and no figure is converted to miles
- **Verification:** Backend: Automated

### CAR-R06 · Cardio belongs to the member
- **Statement:** A cardio session and a cardio draft MUST be reachable only by their owner, MUST belong to the data of the member (included in the export of propose 15 and removed when the member's data is removed, with no audit entry written for them), and MUST be removed from every figure when deleted.
- **Evidence** (internal):
  - fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/history/service.py:87 · owned
  - fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/workouts/service.py:18 · current_draft

#### CAR-031 · Another member cannot reach a cardio session or draft
- **Type:** Failure
- **Priority:** High
- **Given** a cardio session and a cardio draft of one member
- **When** another member reads, deletes or finishes them and lists History
- **Then** the session routes answer 404, the member has no draft to finish, and the session is in no list of the other member
- **Verification:** Backend: Automated

### CAR-R07 · Cardio logger
- **Statement:** Registrar cardio in Entreno MUST open the cardio logger, which MUST offer a stopwatch mode and a manual mode, start a draft only when the member chooses the first activity in stopwatch mode, show the time of a running entry from the server marks in a timer with large figures and a running indicator, autosave the draft, explain a save failure with a retry, keep the unsaved input on a version conflict and offer the latest version, allow a next entry, let the member adjust the duration when finishing, ask for confirmation before discarding and show targets when the draft comes from a cardio routine; leaving stopwatch mode MUST also leave its focused view.
- **Evidence** (internal): fitos-web@7bd82e73bd49fe25e8aab4d21a616444ae587e33 app/sessions/CardioLogger.tsx:8 · CardioLogger

#### CAR-032 · Registrar cardio opens the logger without creating a draft
- **Type:** Success
- **Priority:** High
- **Given** a member without a draft in Entreno
- **When** the member taps Registrar cardio, sees the logger and chooses Correr in stopwatch mode
- **Then** the logger first offers Cronómetro and Manual and the cardio picker, no draft exists until Correr is chosen, then one request starts a free cardio draft with that entry and the logger shows the name «Cardio 11 dic», the time 00:00:00, Iniciar, the fields Distancia, Pulsaciones medias and Notas, and Terminar disabled
- **Verification:** Web: Automated


#### CAR-033 · The stopwatch starts, pauses and resumes
- **Type:** Success
- **Priority:** High
- **Given** a cardio logger with an entry of Correr
- **When** the member taps Iniciar, waits, taps Pausar and then Reanudar
- **Then** each tap sends one timer action with the saved version, the time counts from the server marks while running, the paused state shows «En pausa» and the saved duration, and Reanudar runs it again
- **Verification:** Web: Automated


#### CAR-034 · A running stopwatch survives closing the tab
- **Type:** Success
- **Priority:** High
- **Given** a cardio draft with an entry running since 10:00:00 and a server that answers 10:05:00
- **When** the member reloads the page or opens Entreno on another device and continues the session
- **Then** the hero shows Continuar sesión and the logger shows the entry running with 05:00 and counting, computed from the server marks and not from the time of the first tab
- **Verification:** Web: Automated


#### CAR-035 · The cardio draft is saved as the member types
- **Type:** Success
- **Given** a cardio logger with an entry
- **When** the member types a distance of 5,2 km, a heart rate of 150 and a note
- **Then** the draft is saved after the input settles with the indicator «Guardado» and a reload shows the same values
- **Verification:** Web: Automated


#### CAR-036 · A failed save keeps the values and offers a retry
- **Type:** Failure
- **Given** a cardio logger whose save fails
- **When** the member types a distance
- **Then** the typed values stay, the logger says «No se ha podido guardar» and offers Reintentar, and the retry saves them
- **Verification:** Web: Automated


#### CAR-037 · A version conflict keeps the input and offers the latest
- **Type:** Failure
- **Priority:** High
- **Given** a cardio logger whose save answers 409 version_conflict with a newer draft
- **When** the member keeps typing
- **Then** the unsaved input stays visible as a read-only list, Terminar is disabled until the latest version is loaded and the member can load it
- **Verification:** Web: Automated


#### CAR-038 · Siguiente entrada adds an entry
- **Type:** Success
- **Given** a cardio logger with a running Correr entry
- **When** the member taps Siguiente entrada and chooses Caminar
- **Then** the first entry is paused with its time, a second entry for Caminar runs and the picker offered only cardio exercises
- **Verification:** Web: Automated


#### CAR-039 · Terminar lets the member adjust the duration and shows the summary
- **Type:** Success
- **Priority:** High
- **Given** a cardio logger with a paused Correr entry of 30 min and a distance of 5 km
- **When** the member taps Terminar, changes the duration to 29 minutes and confirms
- **Then** the review step shows the duration in hours and minutes, the distance and the heart rate, saving sends the adjusted duration and the summary shows «Cardio guardado» with 29 min, 5,00 km and the pace «5:48 min/km»
- **Verification:** Web: Automated


#### CAR-040 · A cardio routine shows its targets in the logger
- **Type:** Success
- **Given** a cardio draft from the routine Rodaje suave with the targets 30 min and 5 km and 10 min
- **When** the member opens the logger
- **Then** each entry shows its target as «Objetivo: 30 min · 5,00 km» and «Objetivo: 10 min» and none is required to finish
- **Verification:** Web: Automated


#### CAR-041 · Discarding a cardio session asks for confirmation
- **Type:** Success
- **Given** a cardio logger with a running entry
- **When** the member chooses to discard it
- **Then** a confirmation says that the draft and its time will be lost and only after confirming is the draft discarded and the member returned to Entreno
- **Verification:** Web: Automated


#### CAR-042 · The web asks what to do with an existing draft
- **Type:** Success
- **Priority:** High
- **Given** a draft of either kind created on another device
- **When** the member taps Registrar cardio and chooses the stopwatch
- **Then** the sheet offers Continuar, Descartar y empezar and Cancelar, Descartar y empezar asks for confirmation and then starts the cardio draft, and the manual form stays available without touching the draft
- **Verification:** Web: Automated


#### CAR-043 · The cardio screens work at three widths
- **Type:** Success
- **Given** a member logging cardio
- **When** the member opens the logger in each state, with a version conflict and with a network error, the manual form and the finish summary at 1280, 768, 390 and 360 px in light and dark and at 200% zoom
- **Then** the layout follows the shell patterns, the logger hides the bottom bar, the time and the primary action stay reachable, the fixed bar and the conflict notice never cover the stopwatch, the digits keep clear of Iniciar and Pausar, Descartar sesión and Confirmar descarte are secondary and not the primary green, and nothing is clipped
- **Verification:** Web: Manual


#### CAR-046 · The save state tells the truth
- **Type:** Failure
- **Given** a member logging cardio whose save fails with a network error
- **When** the member types a value
- **Then** the screen shows «No guardado» with a retry and never «Guardado» while the last save failed, and shows «Guardado» again after a retry succeeds
- **Verification:** Web: Automated


#### CAR-047 · Ver en Historial opens the Sesiones segment
- **Type:** Success
- **Given** a member who has just saved a cardio session by the logger or by the manual form
- **When** the member presses Ver en Historial
- **Then** Entreno opens on its Sesiones segment with the new session listed, and the address is the canonical route of that segment
- **Verification:** Web: Automated


#### CAR-048 · The stopwatch reads as a running timer
- **Type:** Success
- **Given** a cardio draft with a running entry, a paused entry, and a member who switches to the manual mode while the stopwatch view is focused
- **When** the logger renders each
- **Then** the running time is a timer with tabular Fraunces figures inside a carved frame and a running indicator named «En marcha», the paused one shows «En pausa» without the indicator, and switching to manual leaves the focused view and shows the bottom bar again
- **Verification:** Web: Automated

### CAR-R08 · Manual cardio form
- **Statement:** The manual form MUST ask for activity, duration in hours and minutes, optional distance in kilometers, optional average heart rate, optional notes and the date and time, MUST use numeric keypads with no steppers, MUST show the exact Spanish messages for each invalid value and MUST work while the member holds a draft of any kind.
- **Evidence** (internal): fitos-web@7bd82e73bd49fe25e8aab4d21a616444ae587e33 app/sessions/CardioManualForm.tsx:12 · CardioManualForm


#### CAR-044 · The manual form saves a session
- **Type:** Success
- **Priority:** High
- **Given** the manual cardio form
- **When** the member chooses Correr, enters 0 hours and 30 minutes, 5,2 km, 150 and a note, and saves
- **Then** the fields Duración (horas y minutos), Distancia (km), Pulsaciones medias (ppm), Notas and Fecha y hora use numeric keypads with no steppers, one request sends 1800 s, 5.20 km and 150, and the summary shows «Cardio guardado» with the duration, the distance and the pace «5:46 min/km»
- **Verification:** Web: Automated


#### CAR-045 · The manual form shows exact messages in Spanish
- **Type:** Failure
- **Priority:** High
- **Given** the manual cardio form
- **When** the member enters 0 minutes, 1000,5 km, 5,123 km, 251 pulsaciones, a note of 501 characters, a start in the future and a name of 81 characters
- **Then** the messages are «La duración debe ser de entre 1 minuto y 24 horas.», «La distancia debe estar entre 0,01 y 1000 km, con dos decimales como máximo.» for both distances, «Las pulsaciones medias deben ser un número entero entre 30 y 250.», «Las notas admiten hasta 500 caracteres.», «La sesión no puede terminar en el futuro ni haber empezado hace más de 30 días.» and «El nombre debe tener entre 1 y 80 caracteres.», each beside its field, and nothing is sent
- **Verification:** Web: Automated


## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.9.0 | v0.9.0 | Delivery | CAR-001, CAR-002, CAR-003, CAR-004, CAR-005, CAR-006, CAR-007, CAR-008, CAR-009, CAR-010, CAR-011, CAR-012, CAR-013, CAR-014, CAR-015, CAR-016, CAR-017, CAR-018, CAR-019, CAR-020, CAR-021, CAR-022, CAR-023, CAR-024, CAR-025, CAR-026, CAR-027, CAR-028, CAR-029, CAR-030, CAR-031, CAR-032, CAR-033, CAR-034, CAR-035, CAR-036, CAR-037, CAR-038, CAR-039, CAR-040, CAR-041, CAR-042, CAR-043, CAR-044, CAR-045, CAR-R01, CAR-R02, CAR-R03, CAR-R04, CAR-R05, CAR-R06, CAR-R07, CAR-R08 |
| v0.9.1 | v0.9.1 | Delivery | CAR-043, CAR-046, CAR-047 |
| v0.9.2 | v0.9.2 | Delivery | CAR-R06 |
| v0.10.0 | v0.10.0 | Delivery | CAR-048, CAR-R07 |
