# RTN — Catalog and routines

## RTN

### RTN-R04 · Routine from a session
- **Delta:** new
- **Statement:** The member MUST be able to create a routine from one of their finished sessions: an active routine with the session exercises in order, one item per session exercise, target sets equal to its completed sets and target reps equal to the reps of its first set, named by the member or after the session, leaving the session unchanged and unlinked; the finish summary of a free session MUST offer Guardar como rutina with the name prefilled.

#### RTN-020 · A free session is saved as a routine
- **Delta:** new
- **Requirement:** RTN-R04
- **Type:** Success
- **Priority:** High
- **Given** the finished free session Pecho y espalda with Press banca 80 kg for 5 twice, Remo con barra 60 kg for 8 and Remo Pendlay 50 kg for 10
- **When** the member saves it as a routine without giving a name
- **Then** the response is 201 with the active routine Pecho y espalda holding Press banca 2 sets of 5, Remo con barra 1 set of 8 and Remo Pendlay 1 set of 10 in that order, listed without a last performed date, and the session keeps routine_id null
- **Verification:** Backend: Automated

#### RTN-021 · The routine name can be chosen
- **Delta:** new
- **Requirement:** RTN-R04
- **Type:** Failure
- **Given** a finished session
- **When** the member saves it as a routine with the name Torso libre, with a blank name and with 256 characters
- **Then** the first is named Torso libre, the second takes the session name and the third answers 422 invalid_name
- **Verification:** Backend: Automated

#### RTN-022 · A repeated exercise keeps its items
- **Delta:** new
- **Requirement:** RTN-R04
- **Type:** Success
- **Given** a finished session with Press banca 80 kg for 5, Remo con barra 60 kg for 8 and Press banca 70 kg for 8 twice
- **When** the member saves it as a routine
- **Then** the routine has three items in that order: Press banca 1 set of 5, Remo con barra 1 set of 8 and Press banca 2 sets of 8
- **Verification:** Backend: Automated

#### RTN-023 · Only the own finished sessions can become routines
- **Delta:** new
- **Requirement:** RTN-R04
- **Type:** Failure
- **Given** a session of another member, a deleted session and a draft
- **When** a member saves each as a routine
- **Then** each response is 404 and no routine is created
- **Verification:** Backend: Automated

#### RTN-024 · An archived exercise does not block the routine
- **Delta:** new
- **Requirement:** RTN-R04
- **Type:** Success
- **Given** a finished session with a custom exercise archived afterwards
- **When** the member saves it as a routine
- **Then** the response is 201 and the routine holds the archived exercise with the archived flag
- **Verification:** Backend: Automated

#### RTN-025 · The finish summary offers Guardar como rutina
- **Delta:** new
- **Requirement:** RTN-R04
- **Type:** Success
- **Priority:** High
- **Given** the finish summary of a free session named Pecho y espalda, and that of a session from a routine
- **When** the member opens each and in the first chooses Guardar como rutina and confirms
- **Then** only the first offers the action with the name filled in, saving sends the request and shows «Rutina guardada» with a link to the routine and no second save, a failure keeps the summary and offers Reintentar, and the second summary has no such action
- **Verification:** Web: Automated
