# RTN — Catalog and routines

## RTN

### RTN-R02 · Create and edit routines
- **Delta:** modified
- **Statement:** A routine MUST have a name and at least one ordered exercise with target sets and reps; edits MUST affect only sessions started afterwards; an archived routine MUST NOT be edited.

### RTN-R03 · Routine lifecycle
- **Delta:** new
- **Statement:** The member MUST be able to duplicate, archive, restore and delete their own routines. A duplicate MUST be a new active routine named after the original with « (copia)» appended, with the same notes and ordered exercises. An archived routine MUST stay readable but MUST NOT be edited or started, and only active routines MUST be listed by default and offered to start. Deletion MUST be definitive for the member, MUST NOT be offered again, and neither archiving nor deleting MUST remove finished sessions, their routine name or a draft already started from the routine. No member MUST reach another member's routines.

#### RTN-008 · Routines are ordered by last performed then name
- **Delta:** modified
- **Requirement:** RTN-R02
- **Type:** Success
- **Given** active and archived routines with different last performed dates and some never performed
- **When** the member lists routines
- **Then** only the active ones are returned, the most recently performed first, then the rest by name
- **Verification:** Backend: Automated

#### RTN-010 · A routine offers its actions in the detail
- **Delta:** modified
- **Requirement:** RTN-R02
- **Type:** Success
- **Given** a member viewing an active routine, and an archived one
- **When** the member looks for actions in each detail
- **Then** the active one offers Editar, Empezar, Duplicar, Archivar and Eliminar, with no overflow menu on the cards, and the archived one offers Restaurar, Duplicar and Eliminar
- **Verification:** Web: Manual

#### RTN-011 · Duplicating copies the routine
- **Delta:** new
- **Requirement:** RTN-R03
- **Type:** Success
- **Priority:** High
- **Given** a routine with ordered exercises, notes, target sets and reps, active or archived
- **When** the member duplicates it
- **Then** the response is 201 with a new active routine named after the original plus « (copia)», the same notes and exercises in the same order, and editing the copy leaves the original unchanged
- **Verification:** Backend: Automated

#### RTN-012 · Archiving hides a routine and restoring brings it back
- **Delta:** new
- **Requirement:** RTN-R03
- **Type:** Success
- **Given** an active routine
- **When** the member archives it and then restores it
- **Then** after archiving it is absent from the default list and present when archived routines are requested, repeating the archive answers 200, and after restoring it is listed again with its previous last performed date
- **Verification:** Backend: Automated

#### RTN-013 · An archived routine is read-only
- **Delta:** new
- **Requirement:** RTN-R03
- **Type:** Failure
- **Priority:** High
- **Given** an archived routine
- **When** the member edits it or starts a session from it, and also reads it
- **Then** editing and starting answer 409 routine_archived with nothing changed and no draft created, and reading answers 200 flagged archived
- **Verification:** Backend: Automated

#### RTN-014 · Deleting a routine keeps the finished sessions
- **Delta:** new
- **Requirement:** RTN-R03
- **Type:** Success
- **Priority:** High
- **Given** an active or archived routine with finished sessions
- **When** the member deletes it
- **Then** the response is 204, reading, editing, duplicating, archiving, restoring, starting and deleting it again answer 404, it is in no list, and History and Progress keep the finished sessions with their routine name
- **Verification:** Backend: Automated

#### RTN-015 · A draft outlives its routine
- **Delta:** new
- **Requirement:** RTN-R03
- **Type:** Success
- **Given** a draft started from a routine
- **When** the member archives or deletes the routine and then finishes the draft
- **Then** the draft stays readable and savable and finishing it creates the session with the routine name it had
- **Verification:** Backend: Automated

#### RTN-016 · Another member's routine cannot be changed
- **Delta:** new
- **Requirement:** RTN-R03
- **Type:** Failure
- **Given** a routine of another member
- **When** a member duplicates, archives, restores or deletes it
- **Then** every response is 404 and the routine is unchanged
- **Verification:** Backend: Automated

#### RTN-017 · The detail offers the actions of the routine state
- **Delta:** new
- **Requirement:** RTN-R03
- **Type:** Success
- **Given** a member in the detail of an active routine and of an archived one
- **When** the member uses the actions
- **Then** the active one offers Editar, Empezar, Duplicar, Archivar and Eliminar, the archived one offers Restaurar, Duplicar and Eliminar and no Editar or Empezar, archiving needs no confirmation, deleting asks for confirmation saying that past sessions are kept and only then calls the API
- **Verification:** Web: Automated

#### RTN-018 · Archived routines have their own view
- **Delta:** new
- **Requirement:** RTN-R03
- **Type:** Success
- **Given** a member with active and archived routines
- **When** the member opens Rutinas and follows Rutinas archivadas
- **Then** the list shows only active routines with the link at its end, the link opens a separate view with only the archived ones, and a restored routine leaves that view and returns to the list
- **Verification:** Web: Automated

#### RTN-019 · The lifecycle screens work at three widths
- **Delta:** new
- **Requirement:** RTN-R03
- **Type:** Success
- **Given** a member with active and archived routines
- **When** the member opens the routine list, a detail, the delete confirmation and the archived view at 1280, 768 and 390 px in light and dark
- **Then** the layout follows the shell patterns, the actions are reachable on mobile and nothing is clipped
- **Verification:** Web: Manual
