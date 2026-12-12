# SES — Session logging

## 4. Functional requirements


### SES-R01 · Session draft
- **Statement:** A member MUST have at most one draft, strength or cardio, with an integer version; starting a strength routine MUST create one pending set per target set with the target reps and an empty load, and starting a cardio routine MUST create one idle entry per item; a draft MUST be resumable on another device.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/workouts/service.py:61 · start
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/workouts/service.py:18 · current_draft
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/routines/snapshot.py:7 · start_from_routine

#### SES-001 · Starting a routine creates the draft
- **Type:** Success
- **Priority:** High
- **Given** a member without a draft
- **When** the member starts a routine
- **Then** the response is 201 with one pending set per target set, target reps and no load
- **Verification:** Backend: Automated


#### SES-002 · Starting with an existing draft conflicts
- **Type:** Failure
- **Given** a member with a draft
- **When** the member starts a routine
- **Then** the response is 409 draft_exists with the draft
- **Verification:** Backend: Automated


#### SES-003 · Starting a routine with a draft asks what to do
- **Type:** Success
- **Given** a member with a draft who starts a routine
- **When** the web asks
- **Then** a sheet offers Continuar, Descartar y empezar and Cancelar
- **Verification:** Web: Automated

#### SES-004 · A draft saved on one device resumes on another
- **Type:** Success
- **Priority:** High
- **Given** a draft saved from device A
- **When** the member opens device B
- **Then** device B loads the same draft and version
- **Verification:** Backend: Automated · Web: Manual


#### SES-005 · Each accepted save raises the version
- **Type:** Success
- **Given** a draft at version n
- **When** a save with base_version n is accepted
- **Then** the response is 200 with version n+1
- **Verification:** Backend: Automated


#### SES-006 · The member discards the draft
- **Type:** Success
- **Given** a member with a draft
- **When** the member discards it
- **Then** the response is 204 and no draft remains
- **Verification:** Backend: Automated

### SES-R02 · Version conflict
- **Statement:** A save of an outdated version MUST keep the saved draft and answer 409 version_conflict with it; the web MUST keep the unsaved input, disable Terminar until the latest version is loaded and then show the unsaved input as a read-only list.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/workouts/service.py:76 · save
  - fitos-web@fd31e13cfb3daf73e0c12253b8109a4e156a18b6 app/sessions/UnsavedChanges.tsx:2 · UnsavedChanges



#### SES-007 · A stale save keeps the saved version
- **Type:** Failure
- **Priority:** High
- **Given** device B saved version 3 and device A holds version 2
- **When** device A saves with base_version 2
- **Then** the response is 409 version_conflict with version 3 and the draft is unchanged
- **Verification:** Backend: Automated


#### SES-008 · The web keeps the input and offers the latest
- **Type:** Failure
- **Priority:** High
- **Given** a save was refused as stale
- **When** the web handles the conflict
- **Then** the unsaved input stays on screen and loading the latest version is offered
- **Verification:** Web: Automated


#### SES-009 · Terminar waits for the latest version
- **Type:** Failure
- **Given** a stale save was refused
- **When** the member has not loaded the latest version
- **Then** Terminar is disabled and, after loading, the unsaved input is shown as a read-only list
- **Verification:** Web: Automated

### SES-R03 · Finish a session
- **Statement:** Finishing MUST require at least one completed set, each completed set MUST have reps above zero and a load of zero or more, a zero-load set MUST add zero volume, pending sets MUST be dropped and the summary MUST show duration, sets and volume and the records the session beats as defined by TRP.
- **Evidence** (internal): fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/workouts/service.py:125 · finish

#### SES-010 · Finishing returns the summary
- **Type:** Success
- **Priority:** High
- **Given** a draft with completed sets
- **When** the member finishes it
- **Then** the response is 201 with duration, sets, volume and the list of beaten records, empty when none, and the draft is deleted
- **Verification:** Backend: Automated

#### SES-011 · A session without completed sets is blocked
- **Type:** Failure
- **Given** a draft whose sets are all pending
- **When** the member finishes it
- **Then** the response is 422 no_completed_set
- **Verification:** Backend: Automated


#### SES-012 · A completed set with zero reps blocks completion
- **Type:** Failure
- **Priority:** High
- **Given** a draft with a completed set of zero reps
- **When** the member finishes it
- **Then** the response is 422 invalid_set with reason reps and its position
- **Verification:** Backend: Automated


#### SES-013 · A zero-load set completes and adds zero volume
- **Type:** Success
- **Priority:** High
- **Given** a draft whose completed set has load 0 and 10 reps
- **When** the member finishes it
- **Then** the session is created and that set adds 0 to the volume
- **Verification:** Backend: Automated


#### SES-014 · Pending sets never reach History or Progreso
- **Type:** Success
- **Priority:** High
- **Given** a draft with completed and pending sets
- **When** the member finishes it
- **Then** only completed sets appear in the detail, the volume and the weekly figures
- **Verification:** Backend: Automated


#### SES-015 · Finishing a stale draft conflicts
- **Type:** Failure
- **Given** a draft whose version changed elsewhere
- **When** the member finishes with the old base_version
- **Then** the response is 409 version_conflict and no session is created
- **Verification:** Backend: Automated

### SES-R04 · Logging aids
- **Statement:** The logger MUST show the latest finished set values for each exercise, copy the previous set when adding one, use a numeric keypad with no steppers, and allow reordering, removing and adding an exercise during the session.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/workouts/service.py:184 · last_time
  - fitos-web@fd31e13cfb3daf73e0c12253b8109a4e156a18b6 app/sessions/SessionLogger.tsx:10 · SessionLogger


#### SES-016 · Última vez uses the latest finished session
- **Type:** Success
- **Given** two finished sessions with the same exercise
- **When** the member asks for last time
- **Then** the sets and date come from the newest non-deleted session, or 204 if none
- **Verification:** Backend: Automated


#### SES-017 · Add set copies the previous set
- **Type:** Success
- **Given** a member logging an exercise with one set in a browser in en-US
- **When** the member adds a set and types «52,5» in the weight
- **Then** the new set copies reps and load of the previous set, weight takes the comma and shows «52,5», and reps use a numeric keypad with no steppers
- **Verification:** Web: Manual

#### SES-018 · Exercises change during the session
- **Type:** Success
- **Given** a member with a draft
- **When** the member reorders, removes and adds an exercise
- **Then** the draft saves the exercises in the new order
- **Verification:** Web: Automated



### SES-R05 · Free session
- **Statement:** A member MUST be able to start a strength draft without a routine, which MUST start empty with a default name «Entreno <d> <mon>» from the start date in the member's timezone, or a name given at start, of 1 to 80 characters and editable while the draft lasts; it MUST follow the draft rules of a routine draft (one draft per member, version conflicts, discard, resume on another device); it MUST accept exercises from the same picker as the routine editor, the same exercise more than once (flagged as in the editor) and archived exercises already held but not new ones; and it MUST finish under the finish rules.
- **Evidence** (internal):
  - fitos-backend@267422d92348a25f5a0d72b0138e604320a50f1b app/workouts/service.py:59 · start
  - fitos-backend@267422d92348a25f5a0d72b0138e604320a50f1b app/workouts/service.py:53 · default_name
  - fitos-web@a0facb831d0d79e49f5c59a6f78fec6413ee4ede app/sessions/StartFree.tsx:9 · StartFree



#### SES-019 · A member starts a free session
- **Type:** Success
- **Priority:** High
- **Given** a member without a draft who starts on Friday 11 December 2026 in Europe/Madrid
- **When** the member starts a session without a routine
- **Then** the response is 201 with a draft that has routine_id null, free true, the name «Entreno 11 dic», no exercise and version 1
- **Verification:** Backend: Automated


#### SES-020 · A free session takes the given name
- **Type:** Success
- **Given** a member without a draft
- **When** the member starts with the name « Pierna en casa », then with a blank name after discarding, then with a name of 81 characters
- **Then** the first draft is named «Pierna en casa», the second gets the default name and the third answers 422 invalid_name
- **Verification:** Backend: Automated


#### SES-021 · Starting from a routine and with a name is rejected
- **Type:** Failure
- **Given** a member with a routine
- **When** the member sends a routine and a name together
- **Then** the response is 422 invalid_start and no draft is created
- **Verification:** Backend: Automated


#### SES-022 · Starting a free session with a draft conflicts
- **Type:** Failure
- **Priority:** High
- **Given** a member with a draft started from a routine, and another member with a free draft
- **When** each starts a free session and the second also starts from a routine
- **Then** each response is 409 draft_exists with the existing draft and no second draft is created
- **Verification:** Backend: Automated


#### SES-023 · The name of a free draft can be edited
- **Type:** Success
- **Given** a free draft at version 1 and a draft started from a routine
- **When** the member saves the free draft with the name Pecho y espalda, saves it again without a name, saves it with a blank name, and saves the routine draft with a name
- **Then** the first answers 200 with the new name and version 2, the second keeps the name, the third answers 422 invalid_name and the last answers 422 name_not_editable
- **Verification:** Backend: Automated


#### SES-024 · A free draft takes exercises, repeated ones included
- **Type:** Success
- **Priority:** High
- **Given** a free draft and the exercises Press banca, Remo con barra and the custom Remo Pendlay
- **When** the member saves the draft with Press banca, Remo con barra, Press banca again and Remo Pendlay, each with sets
- **Then** the response is 200 and the draft holds the four exercises in that order, Press banca twice with its own sets each time
- **Verification:** Backend: Automated


#### SES-025 · A free session finishes with its summary
- **Type:** Success
- **Priority:** High
- **Given** a free draft named Pecho y espalda started 50 minutes earlier with Press banca 80 kg for 5 twice, Remo con barra 60 kg for 8 and Remo Pendlay 50 kg for 10 completed and one more pending set of 50 kg for 10
- **When** the member finishes it
- **Then** the response is 201 with duration 3000 s, 4 sets and a volume of 1780 kg, the session has routine_id null and the name Pecho y espalda, the pending set is dropped and the draft is deleted
- **Verification:** Backend: Automated


#### SES-026 · A free draft without completed sets cannot finish
- **Type:** Failure
- **Given** a free draft with no exercise, and another with one exercise whose sets are pending
- **When** the member finishes each
- **Then** both answer 422 no_completed_set and the drafts are kept
- **Verification:** Backend: Automated


#### SES-027 · A stale save of a free draft conflicts
- **Type:** Failure
- **Given** a free draft saved from device B as version 3 while device A holds version 2
- **When** device A saves with base_version 2
- **Then** the response is 409 version_conflict with version 3 and the draft is unchanged
- **Verification:** Backend: Automated


#### SES-028 · A free draft can be discarded
- **Type:** Success
- **Given** a free draft with exercises
- **When** the member discards it
- **Then** the response is 204 and no draft remains
- **Verification:** Backend: Automated


#### SES-035 · The empty logger invites to add the first exercise
- **Type:** Success
- **Priority:** High
- **Given** a member who just started a free session
- **When** the member sees the logger and chooses Añadir ejercicio
- **Then** the logger shows the name, the text «Añade tu primer ejercicio», Terminar disabled and the same full-screen picker as the routine editor, and after choosing Press banca it shows one set row
- **Verification:** Web: Automated


#### SES-036 · The member renames the free session from the logger
- **Type:** Success
- **Given** a free session in the logger
- **When** the member edits the name to Pierna en casa
- **Then** the draft is saved with that name and the header shows it after reloading
- **Verification:** Web: Automated


#### SES-037 · The same exercise twice is flagged
- **Type:** Success
- **Given** a free session with Press banca
- **When** the member adds Press banca again
- **Then** the logger flags the repeated exercise as the routine editor does and keeps both
- **Verification:** Web: Automated


#### SES-038 · A free draft resumes after reloading
- **Type:** Success
- **Priority:** High
- **Given** a free draft with two exercises and a completed set
- **When** the member reloads the page and opens Entreno
- **Then** the hero shows Continuar sesión and the logger shows the same name, exercises and set
- **Verification:** Web: Automated


#### SES-039 · The web asks what to do with an existing draft
- **Type:** Success
- **Given** a draft created on another device while the hero offered Entreno libre
- **When** the member taps Entreno libre
- **Then** the sheet offers Continuar, Descartar y empezar and Cancelar, and Descartar y empezar asks for confirmation and then starts the free session
- **Verification:** Web: Automated


#### SES-040 · Discarding a free session asks for confirmation
- **Type:** Success
- **Given** a free session with a completed set
- **When** the member chooses to discard it
- **Then** a confirmation says that the draft will be lost and only after confirming the draft is discarded and the member returns to Entreno
- **Verification:** Web: Automated


#### SES-041 · The free session screens work at three widths
- **Type:** Success
- **Given** a member starting a free session
- **When** the member opens the hero, the empty logger, the picker, a logger with series and the finish summary at 1280, 768, 390 and 360 px in light and dark and scrolls to the top, the middle and the end
- **Then** the layout follows the shell patterns, the logger hides the bottom bar, the fixed Terminar and Descartar bar never covers Añadir serie, Añadir ejercicio or the Peso, Reps and Completada labels, the labels sit in one aligned row per series, Descartar is secondary and not the primary green, and nothing is clipped
- **Verification:** Web: Manual

### SES-R06 · Free sessions count like any session
- **Statement:** A finished free session MUST be a normal finished session: listed in History with its name, counted in the weekly figures and today's sessions, in the weekly volume and the training streak, considered by records, new-record detection, progression and Última vez, and removed from all of them when deleted.
- **Evidence** (internal):
  - fitos-backend@267422d92348a25f5a0d72b0138e604320a50f1b app/workouts/service.py:167 · finish
  - fitos-backend@267422d92348a25f5a0d72b0138e604320a50f1b app/history/service.py:58 · list_sessions


#### SES-029 · Free sessions count in the week and the volume
- **Type:** Success
- **Priority:** High
- **Given** this week a session from a routine with 100 kg for 5 and a free session with a volume of 1780 kg
- **When** the member reads the weekly progress and today's sessions
- **Then** the week has 2 sessions and 2280 kg and today's list holds the free session with its name
- **Verification:** Backend: Automated


#### SES-030 · Free sessions count towards the streak
- **Type:** Success
- **Priority:** High
- **Given** a complete week with the default target of 3 holding one session from a routine and two free sessions
- **When** the member reads the training progress and then deletes one free session
- **Then** the streak is 1 current and 1 best week, and after the deletion the week is not met and both are 0
- **Verification:** Backend: Automated


#### SES-031 · Free sessions take part in records
- **Type:** Success
- **Priority:** High
- **Given** a session from a routine with Press banca 80 kg for 5 and a free session that finishes with Press banca 82.5 kg for 3 and Remo Pendlay 50 kg for 10 never done before
- **When** the member finishes the free session and reads the records
- **Then** new_records holds only Press banca with 82.5 kg and 3 reps, the records show Press banca 82.5 kg for 3 and the first Remo Pendlay is not reported
- **Verification:** Backend: Automated


#### SES-032 · History lists a free session with its name
- **Type:** Success
- **Priority:** High
- **Given** a free session named Pecho y espalda and a session from the routine Torso A
- **When** the member lists History and opens the free session
- **Then** both are listed newest first with their names and free true for the first only, and the detail has routine_id null, the name and its exercises
- **Verification:** Backend: Automated


#### SES-033 · Última vez uses free sessions
- **Type:** Success
- **Given** a finished free session with Press banca 80 kg for 5 twice and no other session with it
- **When** the member asks for the last time of Press banca
- **Then** the sets are 80 kg for 5 twice and the date is that of the free session
- **Verification:** Backend: Automated


#### SES-034 · Deleting a free session removes its figures
- **Type:** Success
- **Given** a free session finished today with a volume of 1780 kg
- **When** the member deletes it
- **Then** the response is 204 and the weekly figures, today's sessions, records and last-time no longer include it
- **Verification:** Backend: Automated


### SES-R07 · Strength and cardio never mix
- **Statement:** A session MUST be strength or cardio, fixed when it starts: a strength draft MUST accept only strength exercises and a cardio draft only cardio entries, a start with a kind and a routine or with an unknown kind MUST be rejected, and one draft per member MUST hold whichever kind either is; the last time of an exercise MUST exist only for strength exercises.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/workouts/service.py:61 · start


#### SES-042 · One draft per member whatever its kind
- **Type:** Failure
- **Priority:** High
- **Given** a member with a strength draft and another member with a cardio draft
- **When** the first starts a cardio draft and the second starts a strength session from a routine
- **Then** each answer is 409 draft_exists with the existing draft of the other kind and no second draft is created
- **Verification:** Backend: Automated


#### SES-043 · A strength draft stays strength
- **Type:** Success
- **Priority:** High
- **Given** a free strength draft
- **When** the member reads it, saves it with the cardio exercise Correr, saves it with entries and finishes it with a completed set
- **Then** the draft has kind strength and entries [], the first save answers 422 wrong_kind, the second 422 draft_kind_mismatch and the finish summary has kind strength with its sets, volume and new_records
- **Verification:** Backend: Automated


#### SES-044 · An invalid start is rejected
- **Type:** Failure
- **Given** a member with a cardio routine and no draft
- **When** the member starts with the routine and the kind cardio, and with the kind yoga
- **Then** both answer 422 invalid_start and no draft is created
- **Verification:** Backend: Automated


#### SES-045 · There is no last time for a cardio exercise
- **Type:** Failure
- **Given** a member with a finished cardio session with Correr
- **When** the member asks for the last time of Correr
- **Then** the response is 404
- **Verification:** Backend: Automated

## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.1.0 | v0.1.0 | Delivery | SES-001, SES-002, SES-003, SES-004, SES-005, SES-006, SES-007, SES-008, SES-009, SES-010, SES-011, SES-012, SES-013, SES-014, SES-015, SES-016, SES-017, SES-018, SES-R01, SES-R02, SES-R03, SES-R04 |
| v0.7.0 | v0.7.0 | Delivery | SES-010, SES-R03 |
| v0.8.0 | v0.8.0 | Delivery | SES-019, SES-020, SES-021, SES-022, SES-023, SES-024, SES-025, SES-026, SES-027, SES-028, SES-029, SES-030, SES-031, SES-032, SES-033, SES-034, SES-035, SES-036, SES-037, SES-038, SES-039, SES-040, SES-041, SES-R05, SES-R06 |
| v0.9.0 | v0.9.0 | Delivery | SES-042, SES-043, SES-044, SES-045, SES-R01, SES-R07 |
| v0.9.1 | v0.9.1 | Delivery | SES-017, SES-041 |
| v0.9.2 | v0.9.2 | Delivery | SES-003, SES-R01 |
