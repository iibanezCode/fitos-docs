# SES — Session logging

## SES

### SES-R05 · Free session
- **Delta:** new
- **Statement:** A member MUST be able to start a strength draft without a routine, which MUST start empty with a default name «Entreno <d> <mon>» from the start date in the member's timezone, or a name given at start, of 1 to 80 characters and editable while the draft lasts; it MUST follow the draft rules of a routine draft (one draft per member, version conflicts, discard, resume on another device); it MUST accept exercises from the same picker as the routine editor, the same exercise more than once (flagged as in the editor) and archived exercises already held but not new ones; and it MUST finish under the finish rules.

### SES-R06 · Free sessions count like any session
- **Delta:** new
- **Statement:** A finished free session MUST be a normal finished session: listed in History with its name, counted in the weekly figures and today's sessions, in the weekly volume and the training streak, considered by records, new-record detection, progression and Última vez, and removed from all of them when deleted.

#### SES-019 · A member starts a free session
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Priority:** High
- **Given** a member without a draft who starts on Friday 11 December 2026 in Europe/Madrid
- **When** the member starts a session without a routine
- **Then** the response is 201 with a draft that has routine_id null, free true, the name «Entreno 11 dic», no exercise and version 1
- **Verification:** Backend: Automated

#### SES-020 · A free session takes the given name
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Given** a member without a draft
- **When** the member starts with the name « Pierna en casa », then with a blank name after discarding, then with a name of 81 characters
- **Then** the first draft is named «Pierna en casa», the second gets the default name and the third answers 422 invalid_name
- **Verification:** Backend: Automated

#### SES-021 · Starting from a routine and with a name is rejected
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Failure
- **Given** a member with a routine
- **When** the member sends a routine and a name together
- **Then** the response is 422 invalid_start and no draft is created
- **Verification:** Backend: Automated

#### SES-022 · Starting a free session with a draft conflicts
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Failure
- **Priority:** High
- **Given** a member with a draft started from a routine, and another member with a free draft
- **When** each starts a free session and the second also starts from a routine
- **Then** each response is 409 draft_exists with the existing draft and no second draft is created
- **Verification:** Backend: Automated

#### SES-023 · The name of a free draft can be edited
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Given** a free draft at version 1 and a draft started from a routine
- **When** the member saves the free draft with the name Pecho y espalda, saves it again without a name, saves it with a blank name, and saves the routine draft with a name
- **Then** the first answers 200 with the new name and version 2, the second keeps the name, the third answers 422 invalid_name and the last answers 422 name_not_editable
- **Verification:** Backend: Automated

#### SES-024 · A free draft takes exercises, repeated ones included
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Priority:** High
- **Given** a free draft and the exercises Press banca, Remo con barra and the custom Remo Pendlay
- **When** the member saves the draft with Press banca, Remo con barra, Press banca again and Remo Pendlay, each with sets
- **Then** the response is 200 and the draft holds the four exercises in that order, Press banca twice with its own sets each time
- **Verification:** Backend: Automated

#### SES-025 · A free session finishes with its summary
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Priority:** High
- **Given** a free draft named Pecho y espalda started 50 minutes earlier with Press banca 80 kg for 5 twice, Remo con barra 60 kg for 8 and Remo Pendlay 50 kg for 10 completed and one more pending set of 50 kg for 10
- **When** the member finishes it
- **Then** the response is 201 with duration 3000 s, 4 sets and a volume of 1780 kg, the session has routine_id null and the name Pecho y espalda, the pending set is dropped and the draft is deleted
- **Verification:** Backend: Automated

#### SES-026 · A free draft without completed sets cannot finish
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Failure
- **Given** a free draft with no exercise, and another with one exercise whose sets are pending
- **When** the member finishes each
- **Then** both answer 422 no_completed_set and the drafts are kept
- **Verification:** Backend: Automated

#### SES-027 · A stale save of a free draft conflicts
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Failure
- **Given** a free draft saved from device B as version 3 while device A holds version 2
- **When** device A saves with base_version 2
- **Then** the response is 409 version_conflict with version 3 and the draft is unchanged
- **Verification:** Backend: Automated

#### SES-028 · A free draft can be discarded
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Given** a free draft with exercises
- **When** the member discards it
- **Then** the response is 204 and no draft remains
- **Verification:** Backend: Automated

#### SES-029 · Free sessions count in the week and the volume
- **Delta:** new
- **Requirement:** SES-R06
- **Type:** Success
- **Priority:** High
- **Given** this week a session from a routine with 100 kg for 5 and a free session with a volume of 1780 kg
- **When** the member reads the weekly progress and today's sessions
- **Then** the week has 2 sessions and 2280 kg and today's list holds the free session with its name
- **Verification:** Backend: Automated

#### SES-030 · Free sessions count towards the streak
- **Delta:** new
- **Requirement:** SES-R06
- **Type:** Success
- **Priority:** High
- **Given** a complete week with the default target of 3 holding one session from a routine and two free sessions
- **When** the member reads the training progress and then deletes one free session
- **Then** the streak is 1 current and 1 best week, and after the deletion the week is not met and both are 0
- **Verification:** Backend: Automated

#### SES-031 · Free sessions take part in records
- **Delta:** new
- **Requirement:** SES-R06
- **Type:** Success
- **Priority:** High
- **Given** a session from a routine with Press banca 80 kg for 5 and a free session that finishes with Press banca 82.5 kg for 3 and Remo Pendlay 50 kg for 10 never done before
- **When** the member finishes the free session and reads the records
- **Then** new_records holds only Press banca with 82.5 kg and 3 reps, the records show Press banca 82.5 kg for 3 and the first Remo Pendlay is not reported
- **Verification:** Backend: Automated

#### SES-032 · History lists a free session with its name
- **Delta:** new
- **Requirement:** SES-R06
- **Type:** Success
- **Priority:** High
- **Given** a free session named Pecho y espalda and a session from the routine Torso A
- **When** the member lists History and opens the free session
- **Then** both are listed newest first with their names and free true for the first only, and the detail has routine_id null, the name and its exercises
- **Verification:** Backend: Automated

#### SES-033 · Última vez uses free sessions
- **Delta:** new
- **Requirement:** SES-R06
- **Type:** Success
- **Given** a finished free session with Press banca 80 kg for 5 twice and no other session with it
- **When** the member asks for the last time of Press banca
- **Then** the sets are 80 kg for 5 twice and the date is that of the free session
- **Verification:** Backend: Automated

#### SES-034 · Deleting a free session removes its figures
- **Delta:** new
- **Requirement:** SES-R06
- **Type:** Success
- **Given** a free session finished today with a volume of 1780 kg
- **When** the member deletes it
- **Then** the response is 204 and the weekly figures, today's sessions, records and last-time no longer include it
- **Verification:** Backend: Automated

#### SES-035 · The empty logger invites to add the first exercise
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Priority:** High
- **Given** a member who just started a free session
- **When** the member sees the logger and chooses Añadir ejercicio
- **Then** the logger shows the name, the text «Añade tu primer ejercicio», Terminar disabled and the same full-screen picker as the routine editor, and after choosing Press banca it shows one set row
- **Verification:** Web: Automated

#### SES-036 · The member renames the free session from the logger
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Given** a free session in the logger
- **When** the member edits the name to Pierna en casa
- **Then** the draft is saved with that name and the header shows it after reloading
- **Verification:** Web: Automated

#### SES-037 · The same exercise twice is flagged
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Given** a free session with Press banca
- **When** the member adds Press banca again
- **Then** the logger flags the repeated exercise as the routine editor does and keeps both
- **Verification:** Web: Automated

#### SES-038 · A free draft resumes after reloading
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Priority:** High
- **Given** a free draft with two exercises and a completed set
- **When** the member reloads the page and opens Entreno
- **Then** the hero shows Continuar sesión and the logger shows the same name, exercises and set
- **Verification:** Web: Automated

#### SES-039 · The web asks what to do with an existing draft
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Given** a draft created on another device while the hero offered Entreno libre
- **When** the member taps Entreno libre
- **Then** the sheet offers Continuar, Descartar y empezar and Cancelar, and Descartar y empezar asks for confirmation and then starts the free session
- **Verification:** Web: Automated

#### SES-040 · Discarding a free session asks for confirmation
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Given** a free session with a completed set
- **When** the member chooses to discard it
- **Then** a confirmation says that the draft will be lost and only after confirming the draft is discarded and the member returns to Entreno
- **Verification:** Web: Automated

#### SES-041 · The free session screens work at three widths
- **Delta:** new
- **Requirement:** SES-R05
- **Type:** Success
- **Given** a member starting a free session
- **When** the member opens the hero, the empty logger, the picker and the finish summary at 1280, 768 and 390 px in light and dark
- **Then** the layout follows the shell patterns, the logger hides the bottom bar and nothing is clipped
- **Verification:** Web: Manual
