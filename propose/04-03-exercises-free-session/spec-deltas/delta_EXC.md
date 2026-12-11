# EXC — Exercise library

## EXC

### EXC-R01 · Custom exercises
- **Delta:** new
- **Statement:** A member MUST be able to create a custom exercise with a name, the type strength (the only type in this propose and not changeable), an optional muscle group and an optional equipment from the allowed lists; a custom exercise MUST be saved as the member's own, MUST appear in their picker, library and routines and sessions, MUST be visible only to its owner and MUST never be offered to or editable by another member.

### EXC-R02 · Exercise names
- **Delta:** new
- **Statement:** A custom exercise name MUST be stored trimmed with whitespace runs collapsed and have 1 to 80 characters, and MUST be unique in the member's own exercises, archived ones included, and against the catalog, comparing names ignoring letter case, accents and extra whitespace; a duplicate MUST be rejected with the existing exercise identified, only equal names MUST count as duplicates (no fuzzy matching), and two members MAY own the same name.

### EXC-R03 · Edit and rename
- **Delta:** new
- **Statement:** The owner MUST be able to edit the name, muscle group and equipment of an active custom exercise; the exercise MUST keep its identity so that routines, drafts, finished sessions, History, records and progression show the new name consistently and keep their sets and figures; the type MUST NOT change, a catalog exercise MUST NOT be edited, deleted or restored, and an archived exercise MUST be restored before it is edited.

### EXC-R04 · Delete or archive
- **Delta:** new
- **Statement:** Deleting a custom exercise that no stored routine item or session exercise references MUST delete it for good and free its name; deleting one that is referenced, including by a deleted routine, a deleted session or the draft, MUST archive it instead; an archived exercise MUST NOT be offered in the picker or the default library, MUST NOT be added to a routine or a draft, MUST stay in the routines, drafts and sessions that hold it with its name and MUST be restorable; deleting a routine MUST NOT delete or archive its exercises.

### EXC-R05 · Library and detail
- **Delta:** new
- **Statement:** The library MUST list the catalog and the member's own exercises ordered by name with search, a Mis ejercicios filter and an Archivados view, and the detail of an exercise MUST show its name, its muscle group and equipment when known, the routines that use it, the number of finished sessions and completed sets, the last performance and the best set of the member's finished sessions, with the figures missing shown as «Sin registro» and never as zero; the library MUST be reachable from a link in Rutinas and the detail from the library, and catalog exercises expose no muscle group or equipment.

### EXC-R06 · Picker and creation sheet
- **Delta:** new
- **Statement:** The exercise picker of the routine editor and of the session logger MUST include the member's own active exercises, marked as propios, and MUST let the member create one from a sheet opened over the picker, without leaving the flow or losing unsaved input; a duplicate name MUST offer the existing exercise, a failed save MUST keep the typed values and offer a retry, and the created exercise MUST be added to the routine or session being edited.

### EXC-R07 · Exercise data model and migration
- **Delta:** new
- **Statement:** The migration MUST keep every existing exercise, routine, session and draft unchanged and MUST make the exercise model able to hold custom exercises, archived ones and a comparison key of the name apart from the name, without alias storage; the downgrade MUST be refused without changing data while a custom exercise or a free session exists.

#### EXC-001 · The migration keeps existing data and prepares custom exercises
- **Delta:** new
- **Requirement:** EXC-R07
- **Type:** Success
- **Priority:** High
- **Given** a database at the previous revision with a member, the seeded catalog, a routine, a finished session and a draft that reference seeded exercises
- **When** the migration runs
- **Then** every seeded exercise keeps its id, slug and name and has no owner, no archive date and the kind strength, the routine, the session and the draft are unchanged, a session without a routine can then be inserted, two members can each hold the name Remo Pendlay while the same member cannot hold the same name twice
- **Verification:** Backend: Automated

#### EXC-002 · The migration can be downgraded and upgraded again
- **Delta:** new
- **Requirement:** EXC-R07
- **Type:** Success
- **Given** a database upgraded to the new revision with no custom exercise and no free session, and another with one custom exercise and one free session
- **When** the first is downgraded and upgraded again and the second is downgraded
- **Then** the first keeps all its rows through both steps, and the second refuses the downgrade with a message that names the custom exercises and free sessions and keeps every row
- **Verification:** Backend: Automated

#### EXC-003 · A member creates a custom exercise
- **Delta:** new
- **Requirement:** EXC-R01
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member
- **When** the member saves the name Remo Pendlay, the muscle group back and the equipment barbell
- **Then** the response is 201 with a custom exercise with slug null, kind strength, archived false, the muscle group back and the equipment barbell, and it appears in the picker and in the library of that member
- **Verification:** Backend: Automated

#### EXC-004 · A custom exercise needs only a name
- **Delta:** new
- **Requirement:** EXC-R01
- **Type:** Success
- **Given** a signed-in member
- **When** the member saves only the name Hip thrust a una pierna
- **Then** the response is 201 with muscle group null and equipment null
- **Verification:** Backend: Automated

#### EXC-005 · An invalid custom exercise is rejected
- **Delta:** new
- **Requirement:** EXC-R01
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves an empty name, a name of 81 characters, the muscle group wings, the equipment rope or the kind cardio
- **Then** each response is 422 invalid_exercise naming the field and its code required, too_long or invalid_value, and nothing is created
- **Verification:** Backend: Automated

#### EXC-006 · A duplicate of an own exercise is rejected
- **Delta:** new
- **Requirement:** EXC-R02
- **Type:** Failure
- **Priority:** High
- **Given** a member with the custom exercise Remo Pendlay
- **When** the member saves « remo  pendlay » and then Rémo Pendlay
- **Then** each response is 409 duplicate_name with the existing exercise (its id, the name Remo Pendlay, custom true, archived false) and no exercise is created
- **Verification:** Backend: Automated

#### EXC-007 · A duplicate of a catalog exercise is rejected
- **Delta:** new
- **Requirement:** EXC-R02
- **Type:** Failure
- **Priority:** High
- **Given** the seeded catalog with Press banca and Extensión de tríceps
- **When** a member saves PRESS BANCA and then Extension de triceps without accents
- **Then** each response is 409 duplicate_name with the catalog exercise (custom false) and nothing is created, while a search for triceps without the accent still does not return the catalog exercise
- **Verification:** Backend: Automated

#### EXC-008 · A near-duplicate is accepted
- **Delta:** new
- **Requirement:** EXC-R02
- **Type:** Success
- **Given** the seeded catalog with Press banca
- **When** a member saves Press de banca and Press banca agarre cerrado
- **Then** both responses are 201, because only names equal after ignoring case, accents and extra whitespace are duplicates
- **Verification:** Backend: Automated

#### EXC-009 · Two members can own the same name
- **Delta:** new
- **Requirement:** EXC-R02
- **Type:** Success
- **Given** a member with the custom exercise Remo Pendlay
- **When** another member saves Remo Pendlay
- **Then** the response is 201 and each member sees only their own exercise
- **Verification:** Backend: Automated

#### EXC-010 · Another member cannot reach a custom exercise
- **Delta:** new
- **Requirement:** EXC-R01
- **Type:** Failure
- **Priority:** High
- **Given** a custom exercise of one member
- **When** another member reads, edits, deletes or restores it by its id, lists the library and the picker, and sends its id in a routine and in a draft
- **Then** the four routes answer 404, the exercise is in none of the lists, the routine and the draft answer 422 unknown_exercise and the exercise is unchanged
- **Verification:** Backend: Automated

#### EXC-011 · The owner edits a custom exercise
- **Delta:** new
- **Requirement:** EXC-R03
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise Remo Pendlay without muscle group
- **When** the owner saves the name Remo Pendlay estricto with the muscle group back and the equipment barbell, then saves the name REMO PENDLAY ESTRICTO, then saves the name Press banca
- **Then** the first two answer 200 with the same id and the third answers 409 duplicate_name and keeps the previous name
- **Verification:** Backend: Automated

#### EXC-012 · A catalog exercise cannot be changed
- **Delta:** new
- **Requirement:** EXC-R03
- **Type:** Failure
- **Given** the seeded catalog
- **When** a member edits, deletes or restores Press banca
- **Then** each response is 409 catalog_exercise and the exercise is unchanged
- **Verification:** Backend: Automated

#### EXC-013 · A rename shows everywhere without changing the figures
- **Delta:** new
- **Requirement:** EXC-R03
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise Remo Pendlay used in the routine Pecho y espalda and in a finished session with 50 kg for 10 reps
- **When** the owner renames it to Remo Pendlay estricto
- **Then** the routine, the session detail, History and the records show the new name with the same exercise id, the record is still 50 kg for 10 reps and the progression keeps its points
- **Verification:** Backend: Automated

#### EXC-014 · An archived exercise must be restored before editing
- **Delta:** new
- **Requirement:** EXC-R03
- **Type:** Failure
- **Given** an archived custom exercise
- **When** the owner edits its name
- **Then** the response is 409 exercise_archived and the exercise is unchanged
- **Verification:** Backend: Automated

#### EXC-015 · An unused exercise is deleted for good
- **Delta:** new
- **Requirement:** EXC-R04
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise that no routine, draft or session references
- **When** the owner deletes it
- **Then** the response is 200 with outcome deleted and exercise null, reading it answers 404, it leaves the library and its name can be saved again
- **Verification:** Backend: Automated

#### EXC-016 · A used exercise is archived and kept where it is used
- **Delta:** new
- **Requirement:** EXC-R04
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise Remo Pendlay used in an active routine and in a finished session
- **When** the owner deletes it
- **Then** the response is 200 with outcome archived and archived true, the picker and the default library no longer list it, the archived library does, and the routine and the session detail keep it with its name and an archived flag
- **Verification:** Backend: Automated

#### EXC-017 · A deleted routine or a draft also makes an exercise archive
- **Delta:** new
- **Requirement:** EXC-R04
- **Type:** Success
- **Given** one custom exercise referenced only by a deleted routine and another referenced only by the current draft
- **When** the owner deletes each
- **Then** both answer 200 with outcome archived and the draft keeps its exercise
- **Verification:** Backend: Automated

#### EXC-018 · An archived exercise cannot be added but is kept where it is
- **Delta:** new
- **Requirement:** EXC-R04
- **Type:** Failure
- **Priority:** High
- **Given** an archived custom exercise that an existing routine and the current draft already hold
- **When** the member creates a routine with it, adds it to another routine, adds it to the draft, and saves the existing routine and the draft unchanged
- **Then** creating and adding answer 422 exercise_archived with the exercise id, and saving the routine and the draft that already hold it answers 200 and keeps it
- **Verification:** Backend: Automated

#### EXC-019 · Restoring brings the exercise back
- **Delta:** new
- **Requirement:** EXC-R04
- **Type:** Success
- **Given** an archived custom exercise
- **When** the owner restores it twice
- **Then** both answers are 200 with archived false, the picker lists it again and it can be edited and added to a routine
- **Verification:** Backend: Automated

#### EXC-020 · An archived name stays reserved
- **Delta:** new
- **Requirement:** EXC-R02
- **Type:** Failure
- **Given** an archived custom exercise Remo Pendlay
- **When** the owner saves Remo Pendlay as a new exercise
- **Then** the response is 409 duplicate_name with the existing exercise flagged archived true
- **Verification:** Backend: Automated

#### EXC-021 · A custom exercise survives deleting its routine
- **Delta:** new
- **Requirement:** EXC-R04
- **Type:** Success
- **Given** a custom exercise used only in one routine
- **When** the member deletes the routine
- **Then** the exercise is still in the library and the picker and is not archived
- **Verification:** Backend: Automated

#### EXC-022 · The picker offers the catalog and the own exercises
- **Delta:** new
- **Requirement:** EXC-R06
- **Type:** Success
- **Priority:** High
- **Given** a member with the custom exercise Remo Pendlay and an archived one, and another member with the custom exercise Remo Zancada
- **When** the member searches remo
- **Then** the result has Remo con barra with custom false and Remo Pendlay with custom true and slug null, ordered by name, with no muscle group or equipment, and neither the archived exercise nor Remo Zancada
- **Verification:** Backend: Automated

#### EXC-023 · The library lists the catalog and the own exercises
- **Delta:** new
- **Requirement:** EXC-R05
- **Type:** Success
- **Priority:** High
- **Given** a member with the custom exercise Remo Pendlay performed on 9 December 2026 and an archived one Press landmine, and another member with Zancada rusa
- **When** the member lists the library, then with source mine, then with archived true, then with source other
- **Then** the first lists the catalog and Remo Pendlay ordered by name ignoring case with the last performed date on Remo Pendlay and no muscle group or equipment on catalog items, the second lists only Remo Pendlay, the third lists only Press landmine and the fourth answers 422 invalid_request
- **Verification:** Backend: Automated

#### EXC-024 · The detail summarizes the history of an exercise
- **Delta:** new
- **Requirement:** EXC-R05
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise Remo Pendlay in one active routine, performed in a session on 7 December with 60 kg for 8 and 60 kg for 6, in a session on 9 December with 62.5 kg for 5, 62.5 kg for 5 and a pending set of 65 kg, and in a deleted session with 70 kg for 5
- **When** the owner reads its detail
- **Then** used is true, routines is 1, the summary has 2 sessions and 4 sets, the last performance is the 9 December session with 62.5 kg for 5 twice, and the best set is 62.5 kg for 5 dated 2026-12-09 with that session id
- **Verification:** Backend: Automated

#### EXC-025 · The detail of an exercise never performed shows nothing, not zero
- **Delta:** new
- **Requirement:** EXC-R05
- **Type:** Success
- **Given** a custom exercise never used
- **When** the owner reads its detail
- **Then** used is false, routines is 0, sessions and sets are 0 and last and best are null
- **Verification:** Backend: Automated

#### EXC-026 · The detail of a catalog exercise hides muscle group and equipment
- **Delta:** new
- **Requirement:** EXC-R05
- **Type:** Success
- **Given** the seeded catalog
- **When** a member reads the detail of Press banca after finishing a session with it
- **Then** the detail has custom false, muscle group and equipment null and the summary of that member only
- **Verification:** Backend: Automated

#### EXC-027 · A member creates an exercise from the picker without losing the routine
- **Delta:** new
- **Requirement:** EXC-R06
- **Type:** Success
- **Priority:** High
- **Given** a member in the routine editor with a typed name and two exercises added, who opens the picker and searches Remo Pendlay without result
- **When** the member chooses Crear «Remo Pendlay», picks Espalda and saves in the sheet
- **Then** the sheet opens over the picker with the name filled in, one request creates the exercise with the muscle group back, the exercise is added as the third one and the typed name and the two exercises are unchanged
- **Verification:** Web: Automated

#### EXC-028 · The sheet explains duplicates and failures
- **Delta:** new
- **Requirement:** EXC-R06
- **Type:** Failure
- **Priority:** High
- **Given** the creation sheet opened from the picker
- **When** the member leaves the name empty, then saves Press banca, then saves a new name while the request fails
- **Then** an empty name shows «Escribe un nombre» and sends nothing, the duplicate shows «Ya existe Press banca» with the action Usar este ejercicio that adds the existing exercise, and the failure keeps the typed values and offers Reintentar
- **Verification:** Web: Automated

#### EXC-029 · The same sheet works in the session logger
- **Delta:** new
- **Requirement:** EXC-R06
- **Type:** Success
- **Given** a member logging a session whose picker is open
- **When** the member creates the exercise Remo Pendlay from the sheet
- **Then** the exercise is added to the session, the draft is saved with it and the sets typed before stay
- **Verification:** Web: Automated

#### EXC-030 · The library is reached from Rutinas and filters by owner
- **Delta:** new
- **Requirement:** EXC-R05
- **Type:** Success
- **Priority:** High
- **Given** a member with the catalog, the custom exercises Remo Pendlay and Hip thrust a una pierna, and the archived one Press landmine
- **When** the member follows Biblioteca de ejercicios in Rutinas, searches remo, selects Mis ejercicios and then Archivados
- **Then** the library lists the catalog and the own exercises with the label Propio, the search keeps the ones that match, Mis ejercicios keeps the two own ones and Archivados shows only Press landmine with the action Restaurar
- **Verification:** Web: Automated

#### EXC-031 · The library explains the empty cases
- **Delta:** new
- **Requirement:** EXC-R05
- **Type:** Success
- **Given** a member without custom exercises, and a search without result
- **When** the member opens Mis ejercicios and then searches zzz
- **Then** Mis ejercicios says «Aún no tienes ejercicios propios» with the action Crear ejercicio and the search says there is no result and offers Crear «zzz»
- **Verification:** Web: Automated

#### EXC-032 · The detail page shows the summary and the last mark
- **Delta:** new
- **Requirement:** EXC-R05
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise with 2 sessions, 4 sets and a best set of 62.5 kg for 5, and another never performed
- **When** the member opens the detail of each
- **Then** the first shows 2 sesiones, 4 series, the last performance and the best set «62,5 kg × 5», the second shows «Sin registro» for each figure and neither shows a zero
- **Verification:** Web: Automated

#### EXC-033 · Renaming warns that past sessions show the new name
- **Delta:** new
- **Requirement:** EXC-R03
- **Type:** Success
- **Given** the edit sheet of a custom exercise used in sessions
- **When** the member changes the name and saves
- **Then** the sheet says that the new name will also appear in past sessions and routines before saving, and after saving the detail shows the new name
- **Verification:** Web: Automated

#### EXC-034 · Deleting asks for confirmation and states the consequence
- **Delta:** new
- **Requirement:** EXC-R04
- **Type:** Success
- **Priority:** High
- **Given** a used custom exercise and an unused one, each in its detail
- **When** the member chooses Eliminar for each and confirms
- **Then** the used one says it will be archived and that its routines and sessions keep it, the unused one says it will be deleted for good, the API is called only after confirming, and the archived one then shows Archivado with Restaurar
- **Verification:** Web: Automated

#### EXC-035 · The routine editor keeps an archived exercise
- **Delta:** new
- **Requirement:** EXC-R04
- **Type:** Success
- **Given** a routine that holds an archived custom exercise
- **When** the member opens it in the editor, reorders and saves, and opens the picker
- **Then** the exercise shows the label Archivado, the save sends it, and the picker does not offer it
- **Verification:** Web: Automated

#### EXC-036 · The exercise screens work at three widths
- **Delta:** new
- **Requirement:** EXC-R05
- **Type:** Success
- **Given** a member with custom exercises
- **When** the member opens the library, the detail, the creation sheet from the picker and the delete confirmation at 1280, 768 and 390 px in light and dark
- **Then** the layout follows the shell patterns, the sheet fits at 390 px with the keyboard open and nothing is clipped
- **Verification:** Web: Manual
