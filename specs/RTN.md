# RTN — Catalog and routines

## 4. Functional requirements


### RTN-R01 · Exercise catalog
- **Statement:** The catalog MUST offer about 60 strength exercises and six cardio exercises with Spanish names and stable English slugs, keep muscle group and equipment without exposing them, and match searches ignoring letter case but not accents.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/router.py:14 · exercises
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:78 · picker
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e alembic/versions/0021_cardio.py:34 · upgrade

#### RTN-001 · Search matches the Spanish name ignoring case
- **Type:** Success
- **Given** the seeded catalog
- **When** a member searches for press in lower case
- **Then** the result includes Press banca
- **Verification:** Backend: Automated


#### RTN-002 · Search does not ignore accents
- **Type:** Success
- **Given** the seeded catalog
- **When** a member searches triceps without the accent
- **Then** the Extensión de tríceps exercise is not returned and a search with the accent returns it
- **Verification:** Backend: Automated


#### RTN-003 · The seed has unique slugs and hides muscle and equipment
- **Type:** Success
- **Given** the seeded catalog
- **When** the exercises are listed
- **Then** every slug is unique and no item exposes muscle group or equipment
- **Verification:** Backend: Automated

### RTN-R02 · Create and edit routines
- **Statement:** A routine MUST have a name and at least one ordered exercise with the targets of its kind, sets and reps for a strength routine and a duration or a distance for a cardio routine (RTN-R05); edits MUST affect only sessions started afterwards; an archived routine MUST NOT be edited.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/routines/service.py:88 · save
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/routines/service.py:72 · check_shape

#### RTN-004 · A member creates a routine
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member
- **When** the member saves a routine with ordered exercises
- **Then** the response is 201 with the routine in the same order
- **Verification:** Backend: Automated


#### RTN-005 · A routine needs an exercise
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves a routine without exercises
- **Then** the response is 422
- **Verification:** Backend: Automated


#### RTN-006 · Editing a routine does not change a finished session
- **Type:** Success
- **Priority:** High
- **Given** a finished session made from a routine
- **When** the member edits the routine
- **Then** the finished session keeps its exercises and sets and the next session starts from the edited routine
- **Verification:** Backend: Automated


#### RTN-007 · Another member's routine is not found
- **Type:** Failure
- **Given** a routine of another member
- **When** a member requests it
- **Then** the response is 404
- **Verification:** Backend: Automated


#### RTN-008 · Routines are ordered by last performed then name
- **Type:** Success
- **Given** active and archived routines with different last performed dates and some never performed
- **When** the member lists routines
- **Then** only the active ones are returned, the most recently performed first, then the rest by name
- **Verification:** Backend: Automated

#### RTN-009 · The editor saves the exercises in order
- **Type:** Success
- **Given** a member in the routine editor
- **When** the member adds, reorders and removes exercises and saves
- **Then** the request carries the exercises in the final order
- **Verification:** Web: Automated


#### RTN-010 · The routine cards have no overflow menu
- **Type:** Success
- **Given** a member viewing Rutinas with active routines
- **When** the member looks at the cards
- **Then** no card has an overflow menu and the actions of a routine are offered in its detail, as RTN-017 describes
- **Verification:** Web: Manual

### RTN-R03 · Routine lifecycle
- **Statement:** The member MUST be able to duplicate, archive, restore and delete their own routines. A duplicate MUST be a new active routine named after the original with « (copia)» appended, with the same notes and ordered exercises. An archived routine MUST stay readable but MUST NOT be edited or started, and only active routines MUST be listed by default and offered to start. Deletion MUST be definitive for the member, MUST NOT be offered again, and neither archiving nor deleting MUST remove finished sessions, their routine name or a draft already started from the routine. No member MUST reach another member's routines.
- **Evidence** (internal):
  - fitos-backend@dab6fc2be91f7a705df45c50c917e527cf5f8c76 app/routines/service.py:58 · duplicate
  - fitos-backend@dab6fc2be91f7a705df45c50c917e527cf5f8c76 app/routines/service.py:69 · archive
  - fitos-web@8b391f4e9aa417fa33fe8cbb60b54c6846293bbe app/routines/RoutineDetail.tsx:15 · RoutineDetail


#### RTN-011 · Duplicating copies the routine
- **Type:** Success
- **Priority:** High
- **Given** a routine with ordered exercises, notes, target sets and reps, active or archived
- **When** the member duplicates it
- **Then** the response is 201 with a new active routine named after the original plus « (copia)», the same notes and exercises in the same order, and editing the copy leaves the original unchanged
- **Verification:** Backend: Automated


#### RTN-012 · Archiving hides a routine and restoring brings it back
- **Type:** Success
- **Given** an active routine
- **When** the member archives it and then restores it
- **Then** after archiving it is absent from the default list and present when archived routines are requested, repeating the archive answers 200, and after restoring it is listed again with its previous last performed date
- **Verification:** Backend: Automated


#### RTN-013 · An archived routine is read-only
- **Type:** Failure
- **Priority:** High
- **Given** an archived routine
- **When** the member edits it or starts a session from it, and also reads it
- **Then** editing and starting answer 409 routine_archived with nothing changed and no draft created, and reading answers 200 flagged archived
- **Verification:** Backend: Automated


#### RTN-014 · Deleting a routine keeps the finished sessions
- **Type:** Success
- **Priority:** High
- **Given** an active or archived routine with finished sessions
- **When** the member deletes it
- **Then** the response is 204, reading, editing, duplicating, archiving, restoring, starting and deleting it again answer 404, it is in no list, and History and Progress keep the finished sessions with their routine name
- **Verification:** Backend: Automated


#### RTN-015 · A draft outlives its routine
- **Type:** Success
- **Given** a draft started from a routine
- **When** the member archives or deletes the routine and then finishes the draft
- **Then** the draft stays readable and savable and finishing it creates the session with the routine name it had
- **Verification:** Backend: Automated


#### RTN-016 · Another member's routine cannot be changed
- **Type:** Failure
- **Given** a routine of another member
- **When** a member duplicates, archives, restores or deletes it
- **Then** every response is 404 and the routine is unchanged
- **Verification:** Backend: Automated


#### RTN-017 · The detail offers the actions of the routine state
- **Type:** Success
- **Given** a member in the detail of an active routine and of an archived one
- **When** the member uses the actions
- **Then** the active one offers Editar, Empezar, Duplicar, Archivar and Eliminar, the archived one offers Restaurar, Duplicar and Eliminar and no Editar or Empezar, archiving needs no confirmation, deleting asks for confirmation saying that past sessions are kept and only then calls the API
- **Verification:** Web: Automated


#### RTN-018 · Archived routines have their own view
- **Type:** Success
- **Given** a member with active and archived routines
- **When** the member opens Rutinas and follows Rutinas archivadas
- **Then** the list shows only active routines with the link at its end, the link opens a separate view with only the archived ones, and a restored routine leaves that view and returns to the list
- **Verification:** Web: Automated


#### RTN-019 · The lifecycle screens work at three widths
- **Type:** Success
- **Given** a member with active and archived routines
- **When** the member opens the routine list, a detail, the delete confirmation and the archived view at 1280, 768 and 390 px in light and dark
- **Then** the layout follows the shell patterns, the actions are reachable on mobile, the Archivada label keeps its distance from Restaurar, Editar is a button like the other actions and nothing is clipped
- **Verification:** Web: Manual

### RTN-R04 · Routine from a session
- **Statement:** The member MUST be able to create a routine from one of their finished strength sessions: an active routine with the session exercises in order, one item per session exercise, target sets equal to its completed sets and target reps equal to the reps of its first set, named by the member or after the session, leaving the session unchanged and unlinked; the finish summary of a free session MUST offer Guardar como rutina with the name prefilled; a cardio session cannot be saved as a routine (RTN-R05).
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/routines/service.py:183 · from_session
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/sessions/FinishSummary.tsx:17 · FinishSummary

#### RTN-020 · A free session is saved as a routine
- **Type:** Success
- **Priority:** High
- **Given** the finished free session Pecho y espalda with Press banca 80 kg for 5 twice, Remo con barra 60 kg for 8 and Remo Pendlay 50 kg for 10
- **When** the member saves it as a routine without giving a name
- **Then** the response is 201 with the active routine Pecho y espalda holding Press banca 2 sets of 5, Remo con barra 1 set of 8 and Remo Pendlay 1 set of 10 in that order, listed without a last performed date, and the session keeps routine_id null
- **Verification:** Backend: Automated


#### RTN-021 · The routine name can be chosen
- **Type:** Failure
- **Given** a finished session
- **When** the member saves it as a routine with the name Torso libre, with a blank name and with 256 characters
- **Then** the first is named Torso libre, the second takes the session name and the third answers 422 invalid_name
- **Verification:** Backend: Automated


#### RTN-022 · A repeated exercise keeps its items
- **Type:** Success
- **Given** a finished session with Press banca 80 kg for 5, Remo con barra 60 kg for 8 and Press banca 70 kg for 8 twice
- **When** the member saves it as a routine
- **Then** the routine has three items in that order: Press banca 1 set of 5, Remo con barra 1 set of 8 and Press banca 2 sets of 8
- **Verification:** Backend: Automated


#### RTN-023 · Only the own finished sessions can become routines
- **Type:** Failure
- **Given** a session of another member, a deleted session and a draft
- **When** a member saves each as a routine
- **Then** each response is 404 and no routine is created
- **Verification:** Backend: Automated


#### RTN-024 · An archived exercise does not block the routine
- **Type:** Success
- **Given** a finished session with a custom exercise archived afterwards
- **When** the member saves it as a routine
- **Then** the response is 201 and the routine holds the archived exercise with the archived flag
- **Verification:** Backend: Automated


#### RTN-025 · The finish summary offers Guardar como rutina
- **Type:** Success
- **Priority:** High
- **Given** the finish summary of a free session named Pecho y espalda, and that of a session from a routine
- **When** the member opens each and in the first chooses Guardar como rutina and confirms
- **Then** only the first offers the action with the name filled in, saving sends the request and shows «Rutina guardada» with a link to the routine and no second save, a failure keeps the summary and offers Reintentar, and the second summary has no such action
- **Verification:** Web: Automated


### RTN-R05 · Routines of one kind
- **Statement:** A routine MUST be of one kind, strength or cardio, chosen when it is created and never changed; a cardio routine MUST accept only cardio exercises and each item MUST have a duration target of 1 minute to 24 hours or a distance target of 0.01 to 1000 km, at least one of them; a strength routine MUST NOT accept cardio exercises; starting a cardio routine MUST open the cardio logger, duplicating MUST keep the kind and the targets, and a cardio session MUST NOT be saved as a routine.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/routines/service.py:88 · save


#### RTN-026 · A member creates a cardio routine
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member with the exercises Correr and Caminar
- **When** the member saves the cardio routine Rodaje suave with Correr targeting 1800 s and 5 km and Caminar targeting 600 s
- **Then** the response is 201 with kind cardio, two items in order with their targets, sets and reps null and the exercise names, and it is listed with kind cardio
- **Verification:** Backend: Automated


#### RTN-027 · A cardio item needs a valid target
- **Type:** Failure
- **Priority:** High
- **Given** a signed-in member
- **When** the member saves a cardio routine with an item with no target, with 59 s, with 0 km and with 5.123 km
- **Then** each answer is 422 invalid_target naming the item, the field and the code required, range, range and decimals, and nothing is created
- **Verification:** Backend: Automated


#### RTN-028 · A routine accepts only exercises of its kind
- **Type:** Failure
- **Priority:** High
- **Given** a member with a strength routine and a cardio routine
- **When** the member creates or saves a cardio routine with Press banca and a strength routine with Correr, and creates a routine without a kind
- **Then** the first two answer 422 wrong_kind with the exercise and the routine without a kind is created as strength
- **Verification:** Backend: Automated


#### RTN-029 · The kind of a routine cannot change and a duplicate keeps it
- **Type:** Success
- **Given** a cardio routine Rodaje suave
- **When** the member saves it with the kind strength and then duplicates it
- **Then** the save answers 422 kind_not_editable and the duplicate is a new active cardio routine named Rodaje suave (copia) with the same items and targets
- **Verification:** Backend: Automated


#### RTN-030 · A cardio session is not saved as a routine
- **Type:** Failure
- **Given** a finished cardio session
- **When** the member saves it as a routine
- **Then** the response is 422 unsupported_kind and no routine is created
- **Verification:** Backend: Automated


#### RTN-031 · The editor asks for the kind and the targets
- **Type:** Success
- **Priority:** High
- **Given** a member opening Crear rutina
- **When** the member chooses Cardio, adds Correr, enters 30 minutes and 5,00 km, adds Caminar with 10 minutes and saves
- **Then** the kind is asked first with Fuerza and Cardio, the cardio editor shows Duración objetivo (min) and Distancia objetivo (km) per item and the cardio picker, an item with no target shows its message, and the saved routine opens in Rutinas with kind Cardio
- **Verification:** Web: Automated


#### RTN-032 · Rutinas shows the kind of each routine
- **Type:** Success
- **Given** a member with a strength routine and a cardio routine
- **When** the member opens Rutinas and the detail of the cardio routine
- **Then** each row shows its kind, the detail shows the targets «30 min · 5,00 km» and «10 min» and offers the same actions as any routine
- **Verification:** Web: Automated


#### RTN-033 · Starting a cardio routine opens the cardio logger
- **Type:** Success
- **Priority:** High
- **Given** a member with the cardio routine Rodaje suave and no draft
- **When** the member taps Empezar in Rutinas
- **Then** one request starts a cardio draft from the routine and the cardio logger opens with its entries and targets
- **Verification:** Web: Automated


#### RTN-034 · The cardio routine screens work at three widths
- **Type:** Success
- **Given** a member editing a cardio routine
- **When** the member opens the editor, the cardio picker and the detail at 1280, 768 and 390 px in light and dark and at 200% zoom
- **Then** the layout follows the shell patterns, the picker offers Crear ejercicio de cardio wherever it says the member can create one, and nothing is clipped
- **Verification:** Web: Manual


#### RTN-035 · The cardio picker creates an exercise
- **Type:** Success
- **Given** a member in the cardio picker of the routine editor
- **When** the member presses Crear ejercicio de cardio, names it «Remo en el río» and saves
- **Then** the creation sheet opens with the kind cardio fixed, the saved exercise is created as a custom cardio exercise and it is selected in the picker
- **Verification:** Web: Automated

## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.1.0 | v0.1.0 | Delivery | RTN-001, RTN-002, RTN-003, RTN-004, RTN-005, RTN-006, RTN-007, RTN-008, RTN-009, RTN-010, RTN-R01, RTN-R02 |
| v0.5.0 | v0.5.0 | Delivery | RTN-008, RTN-010, RTN-011, RTN-012, RTN-013, RTN-014, RTN-015, RTN-016, RTN-017, RTN-018, RTN-019, RTN-R02, RTN-R03 |
| v0.8.0 | v0.8.0 | Delivery | RTN-020, RTN-021, RTN-022, RTN-023, RTN-024, RTN-025, RTN-R04 |
| v0.9.0 | v0.9.0 | Delivery | RTN-026, RTN-027, RTN-028, RTN-029, RTN-030, RTN-031, RTN-032, RTN-033, RTN-034, RTN-R01, RTN-R05 |
| v0.9.1 | v0.9.1 | Delivery | RTN-019, RTN-034, RTN-035 |
| v0.9.2 | v0.9.2 | Delivery | RTN-010, RTN-R01, RTN-R02, RTN-R04 |
