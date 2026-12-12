# RTN — Catalog and routines

## RTN

### RTN-R02 · Create and edit routines
- **Delta:** modified
- **Reason:** Qualify the targets by routine kind.
- **Statement:** A routine MUST have a name and at least one ordered exercise with the targets of its kind, sets and reps for a strength routine and a duration or a distance for a cardio routine (RTN-R05); edits MUST affect only sessions started afterwards; an archived routine MUST NOT be edited.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/routines/service.py:88 · save
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/routines/service.py:72 · check_shape

### RTN-R04 · Routine from a session
- **Delta:** modified
- **Reason:** Only finished strength sessions become routines.
- **Statement:** The member MUST be able to create a routine from one of their finished strength sessions: an active routine with the session exercises in order, one item per session exercise, target sets equal to its completed sets and target reps equal to the reps of its first set, named by the member or after the session, leaving the session unchanged and unlinked; the finish summary of a free session MUST offer Guardar como rutina with the name prefilled; a cardio session cannot be saved as a routine (RTN-R05).
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/routines/service.py:183 · from_session
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/sessions/FinishSummary.tsx:17 · FinishSummary

### RTN-R01 · Exercise catalog
- **Delta:** modified
- **Reason:** Evidence refreshed to the cardio catalog (statement unchanged).
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/router.py:14 · exercises
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:78 · picker
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e alembic/versions/0021_cardio.py:34 · upgrade

#### RTN-010 · The routine cards have no overflow menu
- **Delta:** modified
- **Requirement:** RTN-R02
- **Reason:** Duplicate of RTN-017 differentiated: the actions of the detail stay in RTN-017 and this manual case keeps only what the automated one cannot see, the absence of an overflow menu on the cards.
- **Type:** Success
- **Given** a member viewing Rutinas with active routines
- **When** the member looks at the cards
- **Then** no card has an overflow menu and the actions of a routine are offered in its detail, as RTN-017 describes
- **Verification:** Web: Manual
