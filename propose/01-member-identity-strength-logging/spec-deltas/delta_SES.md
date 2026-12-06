# SES — Session logging

## SES

### SES-R01 · Session draft
- **Delta:** new
- **Statement:** A member MUST have at most one draft with an integer version; starting a routine MUST create one pending set per target set with the target reps and an empty load; a draft MUST be resumable on another device.

#### SES-001 · Starting a routine creates the draft
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a member without a draft
- **When** the member starts a routine
- **Then** the response is 201 with one pending set per target set, target reps and no load
- **Verification:** Backend: Automated

#### SES-002 · Starting with an existing draft conflicts
- **Delta:** new
- **Type:** Failure
- **Given** a member with a draft
- **When** the member starts a routine
- **Then** the response is 409 draft_exists with the draft
- **Verification:** Backend: Automated

#### SES-003 · The member chooses what to do with the draft
- **Delta:** new
- **Type:** Success
- **Given** a member with a draft who starts a routine
- **When** the web asks
- **Then** a sheet offers continue, discard and start, or cancel
- **Verification:** Web: Automated

#### SES-004 · A draft saved on one device resumes on another
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a draft saved from device A
- **When** the member opens device B
- **Then** device B loads the same draft and version
- **Verification:** Backend: Automated · Web: Manual

#### SES-005 · Each accepted save raises the version
- **Delta:** new
- **Type:** Success
- **Given** a draft at version n
- **When** a save with base_version n is accepted
- **Then** the response is 200 with version n+1
- **Verification:** Backend: Automated

#### SES-006 · The member discards the draft
- **Delta:** new
- **Type:** Success
- **Given** a member with a draft
- **When** the member discards it
- **Then** the response is 204 and no draft remains
- **Verification:** Backend: Automated

### SES-R02 · Version conflict
- **Delta:** new
- **Statement:** A save of an outdated version MUST keep the saved draft and answer 409 version_conflict with it; the web MUST keep the unsaved input, disable Terminar until the latest version is loaded and then show the unsaved input as a read-only list.

#### SES-007 · A stale save keeps the saved version
- **Delta:** new
- **Type:** Failure
- **Priority:** High
- **Given** device B saved version 3 and device A holds version 2
- **When** device A saves with base_version 2
- **Then** the response is 409 version_conflict with version 3 and the draft is unchanged
- **Verification:** Backend: Automated

#### SES-008 · The web keeps the input and offers the latest
- **Delta:** new
- **Type:** Failure
- **Priority:** High
- **Given** a save was refused as stale
- **When** the web handles the conflict
- **Then** the unsaved input stays on screen and loading the latest version is offered
- **Verification:** Web: Automated

#### SES-009 · Terminar waits for the latest version
- **Delta:** new
- **Type:** Failure
- **Given** a stale save was refused
- **When** the member has not loaded the latest version
- **Then** Terminar is disabled and, after loading, the unsaved input is shown as a read-only list
- **Verification:** Web: Automated

### SES-R03 · Finish a session
- **Delta:** new
- **Statement:** Finishing MUST require at least one completed set, each completed set MUST have reps above zero and a load of zero or more, a zero-load set MUST add zero volume, pending sets MUST be dropped and the summary MUST show duration, sets and volume.

#### SES-010 · Finishing returns the summary
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a draft with completed sets
- **When** the member finishes it
- **Then** the response is 201 with duration, sets and volume, and the draft is deleted
- **Verification:** Backend: Automated

#### SES-011 · A session without completed sets is blocked
- **Delta:** new
- **Type:** Failure
- **Given** a draft whose sets are all pending
- **When** the member finishes it
- **Then** the response is 422 no_completed_set
- **Verification:** Backend: Automated

#### SES-012 · A completed set with zero reps blocks completion
- **Delta:** new
- **Type:** Failure
- **Priority:** High
- **Given** a draft with a completed set of zero reps
- **When** the member finishes it
- **Then** the response is 422 invalid_set with reason reps and its position
- **Verification:** Backend: Automated

#### SES-013 · A zero-load set completes and adds zero volume
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a draft whose completed set has load 0 and 10 reps
- **When** the member finishes it
- **Then** the session is created and that set adds 0 to the volume
- **Verification:** Backend: Automated

#### SES-014 · Pending sets never reach History or Progreso
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a draft with completed and pending sets
- **When** the member finishes it
- **Then** only completed sets appear in the detail, the volume and the weekly figures
- **Verification:** Backend: Automated

#### SES-015 · Finishing a stale draft conflicts
- **Delta:** new
- **Type:** Failure
- **Given** a draft whose version changed elsewhere
- **When** the member finishes with the old base_version
- **Then** the response is 409 version_conflict and no session is created
- **Verification:** Backend: Automated

### SES-R04 · Logging aids
- **Delta:** new
- **Statement:** The logger MUST show the latest finished set values for each exercise, copy the previous set when adding one, use a numeric keypad with no steppers, and allow reordering, removing and adding an exercise during the session.

#### SES-016 · Última vez uses the latest finished session
- **Delta:** new
- **Type:** Success
- **Given** two finished sessions with the same exercise
- **When** the member asks for last time
- **Then** the sets and date come from the newest non-deleted session, or 204 if none
- **Verification:** Backend: Automated

#### SES-017 · Add set copies the previous set
- **Delta:** new
- **Type:** Success
- **Given** a member logging an exercise with one set
- **When** the member adds a set
- **Then** the new set copies reps and load of the previous set, and weight and reps use a numeric keypad with no steppers
- **Verification:** Web: Manual

#### SES-018 · Exercises change during the session
- **Delta:** new
- **Type:** Success
- **Given** a member with a draft
- **When** the member reorders, removes and adds an exercise
- **Then** the draft saves the exercises in the new order
- **Verification:** Web: Automated
