# EXC — Exercise library

## 4. Functional requirements


### EXC-R01 · Custom exercises
- **Statement:** A member MUST be able to create a custom exercise with a name, a type that is strength or cardio and never changes afterwards and, for a strength exercise only, an optional muscle group and an optional equipment from the allowed lists; a custom exercise MUST be saved as the member's own, MUST appear in their picker, library and routines and sessions, MUST be visible only to its owner and MUST never be offered to or editable by another member.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:228 · create
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:180 · validate
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/routines/ExerciseSheet.tsx:11 · ExerciseSheet

#### EXC-003 · A member creates a custom exercise
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member
- **When** the member saves the name Remo Pendlay, the muscle group back and the equipment barbell
- **Then** the response is 201 with a custom exercise with slug null, kind strength, archived false, the muscle group back and the equipment barbell, and it appears in the picker and in the library of that member
- **Verification:** Backend: Automated


#### EXC-004 · A custom exercise needs only a name
- **Type:** Success
- **Given** a signed-in member
- **When** the member saves only the name Hip thrust a una pierna
- **Then** the response is 201 with muscle group null and equipment null
- **Verification:** Backend: Automated


#### EXC-005 · An invalid custom exercise is rejected
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves an empty name, a name of 81 characters, the muscle group wings, the equipment rope or the kind yoga
- **Then** each response is 422 invalid_exercise naming the field and its code required, too_long or invalid_value, and nothing is created
- **Verification:** Backend: Automated

#### EXC-010 · Another member cannot reach a custom exercise
- **Type:** Failure
- **Priority:** High
- **Given** a custom exercise of one member
- **When** another member reads, edits, deletes or restores it by its id, lists the library and the picker, and sends its id in a routine and in a draft
- **Then** the four routes answer 404, the exercise is in none of the lists, the routine and the draft answer 422 unknown_exercise and the exercise is unchanged
- **Verification:** Backend: Automated

### EXC-R02 · Exercise names
- **Statement:** A custom exercise name MUST be stored trimmed with whitespace runs collapsed and have 1 to 80 characters, and MUST be unique in the member's own exercises, archived ones included, and against the catalog, comparing names ignoring letter case, accents and extra whitespace; a duplicate MUST be rejected with the existing exercise identified, only equal names MUST count as duplicates (no fuzzy matching), and two members MAY own the same name.
- **Evidence** (internal):
  - fitos-backend@267422d92348a25f5a0d72b0138e604320a50f1b app/catalog/service.py:164 · find_duplicate
  - fitos-backend@267422d92348a25f5a0d72b0138e604320a50f1b app/name_key.py:1 · name_key



#### EXC-006 · A duplicate of an own exercise is rejected
- **Type:** Failure
- **Priority:** High
- **Given** a member with the custom exercise Remo Pendlay
- **When** the member saves « remo  pendlay » and then Rémo Pendlay
- **Then** each response is 409 duplicate_name with the existing exercise (its id, the name Remo Pendlay, custom true, archived false) and no exercise is created
- **Verification:** Backend: Automated


#### EXC-007 · A duplicate of a catalog exercise is rejected
- **Type:** Failure
- **Priority:** High
- **Given** the seeded catalog with Press banca and Extensión de tríceps
- **When** a member saves PRESS BANCA and then Extension de triceps without accents
- **Then** each response is 409 duplicate_name with the catalog exercise (custom false) and nothing is created, while a search for triceps without the accent still does not return the catalog exercise
- **Verification:** Backend: Automated


#### EXC-008 · A near-duplicate is accepted
- **Type:** Success
- **Given** the seeded catalog with Press banca
- **When** a member saves Press de banca and Press banca con pausa
- **Then** both responses are 201, because only names equal after ignoring case, accents and extra whitespace are duplicates
- **Verification:** Backend: Automated


#### EXC-009 · Two members can own the same name
- **Type:** Success
- **Given** a member with the custom exercise Remo Pendlay
- **When** another member saves Remo Pendlay
- **Then** the response is 201 and each member sees only their own exercise
- **Verification:** Backend: Automated


#### EXC-020 · An archived name stays reserved
- **Type:** Failure
- **Given** an archived custom exercise Remo Pendlay
- **When** the owner saves Remo Pendlay as a new exercise
- **Then** the response is 409 duplicate_name with the existing exercise flagged archived true
- **Verification:** Backend: Automated

### EXC-R03 · Edit and rename
- **Statement:** The owner MUST be able to edit the name, muscle group and equipment of an active custom exercise; the exercise MUST keep its identity so that routines, drafts, finished sessions, History, records and progression show the new name consistently and keep their sets and figures; the type MUST NOT change, a catalog exercise MUST NOT be edited, deleted or restored, and an archived exercise MUST be restored before it is edited.
- **Evidence** (internal):
  - fitos-backend@267422d92348a25f5a0d72b0138e604320a50f1b app/catalog/service.py:207 · update
  - fitos-web@a0facb831d0d79e49f5c59a6f78fec6413ee4ede app/exercises/ExerciseDetail.tsx:13 · ExerciseDetail



#### EXC-011 · The owner edits a custom exercise
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise Remo Pendlay without muscle group
- **When** the owner saves the name Remo Pendlay estricto with the muscle group back and the equipment barbell, then saves the name REMO PENDLAY ESTRICTO, then saves the name Press banca
- **Then** the first two answer 200 with the same id and the third answers 409 duplicate_name and keeps the previous name
- **Verification:** Backend: Automated


#### EXC-012 · A catalog exercise cannot be changed
- **Type:** Failure
- **Given** the seeded catalog
- **When** a member edits, deletes or restores Press banca
- **Then** each response is 409 catalog_exercise and the exercise is unchanged
- **Verification:** Backend: Automated


#### EXC-013 · A rename shows everywhere without changing the figures
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise Remo Pendlay used in the routine Pecho y espalda and in a finished session with 50 kg for 10 reps
- **When** the owner renames it to Remo Pendlay estricto
- **Then** the routine, the session detail, History and the records show the new name with the same exercise id, the record is still 50 kg for 10 reps and the progression keeps its points
- **Verification:** Backend: Automated


#### EXC-014 · An archived exercise must be restored before editing
- **Type:** Failure
- **Given** an archived custom exercise
- **When** the owner edits its name
- **Then** the response is 409 exercise_archived and the exercise is unchanged
- **Verification:** Backend: Automated


#### EXC-033 · Renaming warns that past sessions show the new name
- **Type:** Success
- **Given** the edit sheet of a custom exercise used in sessions
- **When** the member changes the name and saves
- **Then** the sheet says that the new name will also appear in past sessions and routines before saving, and after saving the detail shows the new name
- **Verification:** Web: Automated

### EXC-R04 · Delete or archive
- **Statement:** Deleting a custom exercise that no stored routine item or session exercise references MUST delete it for good and free its name; deleting one that is referenced, including by a deleted routine, a deleted session or the draft, MUST archive it instead; an archived exercise MUST NOT be offered in the picker or the default library, MUST NOT be added to a routine or a draft, MUST stay in the routines, drafts and sessions that hold it with its name and MUST be restorable; deleting a routine MUST NOT delete or archive its exercises.
- **Evidence** (internal):
  - fitos-backend@267422d92348a25f5a0d72b0138e604320a50f1b app/catalog/service.py:244 · delete
  - fitos-backend@267422d92348a25f5a0d72b0138e604320a50f1b app/catalog/service.py:259 · restore
  - fitos-web@a0facb831d0d79e49f5c59a6f78fec6413ee4ede app/exercises/ExerciseDeleteDialog.tsx:1 · ExerciseDeleteDialog



#### EXC-015 · An unused exercise is deleted for good
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise that no routine, draft or session references
- **When** the owner deletes it
- **Then** the response is 200 with outcome deleted and exercise null, reading it answers 404, it leaves the library and its name can be saved again
- **Verification:** Backend: Automated


#### EXC-016 · A used exercise is archived and kept where it is used
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise Remo Pendlay used in an active routine and in a finished session
- **When** the owner deletes it
- **Then** the response is 200 with outcome archived and archived true, the picker and the default library no longer list it, the archived library does, and the routine and the session detail keep it with its name and an archived flag
- **Verification:** Backend: Automated


#### EXC-017 · A deleted routine or a draft also makes an exercise archive
- **Type:** Success
- **Given** one custom exercise referenced only by a deleted routine and another referenced only by the current draft
- **When** the owner deletes each
- **Then** both answer 200 with outcome archived and the draft keeps its exercise
- **Verification:** Backend: Automated


#### EXC-018 · An archived exercise cannot be added but is kept where it is
- **Type:** Failure
- **Priority:** High
- **Given** an archived custom exercise that an existing routine and the current draft already hold
- **When** the member creates a routine with it, adds it to another routine, adds it to the draft, and saves the existing routine and the draft unchanged
- **Then** creating and adding answer 422 exercise_archived with the exercise id, and saving the routine and the draft that already hold it answers 200 and keeps it
- **Verification:** Backend: Automated


#### EXC-019 · Restoring brings the exercise back
- **Type:** Success
- **Given** an archived custom exercise
- **When** the owner restores it twice
- **Then** both answers are 200 with archived false, the picker lists it again and it can be edited and added to a routine
- **Verification:** Backend: Automated


#### EXC-021 · A custom exercise survives deleting its routine
- **Type:** Success
- **Given** a custom exercise used only in one routine
- **When** the member deletes the routine
- **Then** the exercise is still in the library and the picker and is not archived
- **Verification:** Backend: Automated


#### EXC-034 · Deleting asks for confirmation and states the consequence
- **Type:** Success
- **Priority:** High
- **Given** a used custom exercise and an unused one, each in its detail
- **When** the member chooses Eliminar for each and confirms
- **Then** the used one says it will be archived and that its routines and sessions keep it, the unused one says it will be deleted for good, the API is called only after confirming, and the archived one then shows Archivado with Restaurar
- **Verification:** Web: Automated


#### EXC-035 · The routine editor keeps an archived exercise
- **Type:** Success
- **Given** a routine that holds an archived custom exercise
- **When** the member opens it in the editor, reorders and saves, and opens the picker
- **Then** the exercise shows the label Archivado, the save sends it, and the picker does not offer it
- **Verification:** Web: Automated

### EXC-R05 · Library and detail
- **Statement:** The library MUST list the catalog and the member's own exercises ordered by name with search, a Mis ejercicios filter and an Archivados view, and the detail of a strength exercise MUST show its name, its muscle group and equipment when known, the routines that use it, the number of finished sessions and completed sets, the last performance and the best set of the member's finished sessions, with the figures missing shown as «Sin registro» and never as zero (the detail of a cardio exercise is defined in EXC-R08); the library MUST be reachable from a link in Rutinas and the detail from the library, and catalog exercises expose no muscle group or equipment.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:87 · library
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:138 · history_summary
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/exercises/ExerciseLibrary.tsx:14 · ExerciseLibrary

#### EXC-023 · The library lists the catalog and the own exercises
- **Type:** Success
- **Priority:** High
- **Given** a member with the custom exercise Remo Pendlay performed on 9 December 2026 and an archived one Press landmine, and another member with Zancada rusa
- **When** the member lists the library, then with source mine, then with archived true, then with source other
- **Then** the first lists the catalog and Remo Pendlay ordered by name ignoring case with the last performed date on Remo Pendlay and no muscle group or equipment on catalog items, the second lists only Remo Pendlay, the third lists only Press landmine and the fourth answers 422 invalid_request
- **Verification:** Backend: Automated


#### EXC-024 · The detail summarizes the history of an exercise
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise Remo Pendlay in one active routine, performed in a session on 7 December with 60 kg for 8 and 60 kg for 6, in a session on 9 December with 62.5 kg for 5, 62.5 kg for 5 and a pending set of 65 kg, and in a deleted session with 70 kg for 5
- **When** the owner reads its detail
- **Then** used is true, routines is 1, the summary has 2 sessions and 4 sets, the last performance is the 9 December session with 62.5 kg for 5 twice, and the best set is 62.5 kg for 5 dated 2026-12-09 with that session id
- **Verification:** Backend: Automated


#### EXC-025 · The detail of an exercise never performed shows nothing, not zero
- **Type:** Success
- **Given** a custom exercise never used
- **When** the owner reads its detail
- **Then** used is false, routines is 0, sessions and sets are 0 and last and best are null
- **Verification:** Backend: Automated


#### EXC-026 · The detail of a catalog exercise hides muscle group and equipment
- **Type:** Success
- **Given** the seeded catalog
- **When** a member reads the detail of Press banca after finishing a session with it
- **Then** the detail has custom false, muscle group and equipment null and the summary of that member only
- **Verification:** Backend: Automated


#### EXC-030 · The library is reached from Rutinas and filters by owner
- **Type:** Success
- **Priority:** High
- **Given** a member with the catalog, the custom exercises Remo Pendlay and Hip thrust a una pierna, and the archived one Press landmine
- **When** the member follows Biblioteca de ejercicios in Rutinas, searches remo, selects Mis ejercicios and then Archivados
- **Then** the library lists the catalog and the own exercises with the label Propio, the search keeps the ones that match, Mis ejercicios keeps the two own ones and Archivados shows only Press landmine with the action Restaurar
- **Verification:** Web: Automated


#### EXC-031 · The library explains the empty cases
- **Type:** Success
- **Given** a member without custom exercises, and a search without result
- **When** the member opens Mis ejercicios and then searches zzz
- **Then** Mis ejercicios says «Aún no tienes ejercicios propios» with the action Crear ejercicio and the search says there is no result and offers Crear «zzz»
- **Verification:** Web: Automated


#### EXC-032 · The detail page shows the summary and the last mark
- **Type:** Success
- **Priority:** High
- **Given** a custom exercise with 2 sessions, 4 sets and a best set of 62.5 kg for 5, and another never performed
- **When** the member opens the detail of each
- **Then** the first shows 2 sesiones, 4 series, the last performance and the best set «62,5 kg × 5», the second shows «Sin registro» for each figure and neither shows a zero
- **Verification:** Web: Automated


#### EXC-036 · The exercise screens work at three widths
- **Type:** Success
- **Given** a member with custom exercises
- **When** the member opens the library, the detail, the creation sheet from the picker and the delete confirmation at 1280, 768 and 390 px in light and dark
- **Then** the layout follows the shell patterns, the sheet fits at 390 px with the keyboard open and nothing is clipped
- **Verification:** Web: Manual

### EXC-R06 · Picker and creation sheet
- **Statement:** The exercise picker of the routine editor and of the session logger MUST include the member's own active exercises of the kind it offers, marked as propios (the cardio pickers are defined in EXC-R08), and MUST let the member create one from a sheet opened over the picker, without leaving the flow or losing unsaved input; a duplicate name MUST offer the existing exercise, a failed save MUST keep the typed values and offer a retry, and the created exercise MUST be added to the routine or session being edited.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:78 · picker
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/routines/ExercisePicker.tsx:7 · ExercisePicker

#### EXC-022 · The picker offers the catalog and the own exercises
- **Type:** Success
- **Priority:** High
- **Given** a member with the custom exercise Remo Pendlay and an archived one, and another member with the custom exercise Remo Zancada
- **When** the member searches remo
- **Then** the result has Remo con barra with custom false and Remo Pendlay with custom true and slug null, ordered by name, with no muscle group or equipment, and neither the archived exercise nor Remo Zancada
- **Verification:** Backend: Automated


#### EXC-027 · A member creates an exercise from the picker without losing the routine
- **Type:** Success
- **Priority:** High
- **Given** a member in the routine editor with a typed name and two exercises added, who opens the picker and searches Remo Pendlay without result
- **When** the member chooses Crear «Remo Pendlay», picks Espalda and saves in the sheet
- **Then** the sheet opens over the picker with the name filled in, one request creates the exercise with the muscle group back, the exercise is added as the third one and the typed name and the two exercises are unchanged
- **Verification:** Web: Automated


#### EXC-028 · The sheet explains duplicates and failures
- **Type:** Failure
- **Priority:** High
- **Given** the creation sheet opened from the picker
- **When** the member leaves the name empty, then saves Press banca, then saves a new name while the request fails
- **Then** an empty name shows «Escribe un nombre» and sends nothing, the duplicate shows «Ya existe Press banca» with the action Usar este ejercicio that adds the existing exercise, and the failure keeps the typed values and offers Reintentar
- **Verification:** Web: Automated


#### EXC-029 · The same sheet works in the session logger
- **Type:** Success
- **Given** a member logging a session whose picker is open
- **When** the member creates the exercise Remo Pendlay from the sheet
- **Then** the exercise is added to the session, the draft is saved with it and the sets typed before stay
- **Verification:** Web: Automated

### EXC-R07 · Exercise data model and migration
- **Statement:** The migration MUST keep every existing exercise, routine, session and draft unchanged and MUST make the exercise model able to hold custom exercises, archived ones and a comparison key of the name apart from the name, without alias storage; the downgrade MUST be refused without changing data while a custom exercise or a free session exists.
- **Evidence** (internal):
  - fitos-backend@267422d92348a25f5a0d72b0138e604320a50f1b app/models.py:47 · Exercise
  - fitos-backend@267422d92348a25f5a0d72b0138e604320a50f1b alembic/versions/0015_custom_exercises.py:19 · upgrade


#### EXC-001 · The migration keeps existing data and prepares custom exercises
- **Type:** Success
- **Priority:** High
- **Given** a database at the previous revision with a member, the seeded catalog, a routine, a finished session and a draft that reference seeded exercises
- **When** the migration runs
- **Then** every seeded exercise keeps its id, slug and name and has no owner, no archive date and the kind strength, the routine, the session and the draft are unchanged, a session without a routine can then be inserted, two members can each hold the name Remo Pendlay while the same member cannot hold the same name twice
- **Verification:** Backend: Automated


#### EXC-002 · The migration can be downgraded and upgraded again
- **Type:** Success
- **Given** a database upgraded to the new revision with no custom exercise and no free session, and another with one custom exercise and one free session
- **When** the first is downgraded and upgraded again and the second is downgraded
- **Then** the first keeps all its rows through both steps, and the second refuses the downgrade with a message that names the custom exercises and free sessions and keeps every row
- **Verification:** Backend: Automated



### EXC-R08 · Cardio exercises
- **Statement:** The catalog MUST include six cardio exercises (Correr, Caminar, Bicicleta, Remo, Elíptica and Natación) with stable slugs, a member MUST be able to create, edit, archive, restore and delete custom cardio exercises under the same name, privacy and archive rules as strength exercises but with no muscle group and no equipment; the picker MUST offer only strength exercises unless the cardio kind is asked for, and the library MUST filter by kind; a cardio exercise MUST NOT be accepted by strength routines and drafts nor a strength exercise by cardio ones; the detail of a cardio exercise MUST summarize its sessions, duration and distance with «Sin registro» for what is missing, and the web MUST offer the kind in the creation sheet and keep each picker to the kind of its context.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:119 · cardio_summary
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:87 · library
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/exercises/ExerciseDetail.tsx:13 · ExerciseDetail
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/routines/ExerciseSheet.tsx:11 · ExerciseSheet


#### EXC-037 · The catalog has six cardio exercises
- **Type:** Success
- **Priority:** High
- **Given** the seeded catalog
- **When** a member lists the library with the kind cardio
- **Then** the items are Correr (running), Caminar (walking), Bicicleta (cycling), Remo (rowing), Elíptica (elliptical) and Natación (swimming) ordered by name, each with kind cardio, custom false, muscle group null and equipment null, the strength exercises keep their slugs and the slugs are unique
- **Verification:** Backend: Automated


#### EXC-038 · A member creates a custom cardio exercise
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member
- **When** the member saves the name Remo en el río with the kind cardio
- **Then** the response is 201 with a custom exercise with slug null, kind cardio, archived false, muscle group null and equipment null, it appears in the cardio picker and in the library and not in the strength picker
- **Verification:** Backend: Automated


#### EXC-039 · A cardio exercise takes no muscle group and keeps its kind
- **Type:** Failure
- **Given** a signed-in member with the custom cardio exercise Remo en el río
- **When** the member creates a cardio exercise with the muscle group back, and edits Remo en el río with the kind strength
- **Then** both answer 422 invalid_exercise, the first with the field muscle_group and the code not_applicable and the second with the field kind and the code invalid_value, and nothing changes
- **Verification:** Backend: Automated


#### EXC-040 · The picker offers one kind at a time
- **Type:** Success
- **Priority:** High
- **Given** a member with the custom cardio exercise Remo en el río and the custom strength exercise Remo Pendlay
- **When** the member searches remo with no kind, with the kind cardio and with the kind run, and lists the library with the kind strength
- **Then** the first lists the strength exercises including Remo Pendlay and none of cardio, the second lists Remo and Remo en el río, the third answers 422 invalid_request and the library lists no cardio exercise
- **Verification:** Backend: Automated


#### EXC-041 · A used cardio exercise is archived and an unused one deleted
- **Type:** Success
- **Priority:** High
- **Given** the custom cardio exercises Remo en el río used by a finished cardio session, Pista de atletismo used only by a cardio routine and Senderismo used by nothing
- **When** the member deletes each
- **Then** the first two answer outcome archived and stay in their session and routine, the third answers outcome deleted and its name is free, and the archived ones cannot be added to a routine or a draft and can be restored
- **Verification:** Backend: Automated


#### EXC-042 · The detail of a cardio exercise summarizes its sessions
- **Type:** Success
- **Given** a member with Correr in two cardio sessions of 1800 s with 5 km and 2400 s with no distance, and Natación never done
- **When** the member reads the detail of each
- **Then** Correr has 2 sessions, duration 4200 s, distance 5.00 km and the last entry, Natación has 0 sessions and null duration, distance and last, and neither has a best set
- **Verification:** Backend: Automated


#### EXC-043 · The creation sheet offers the kind
- **Type:** Success
- **Priority:** High
- **Given** the creation sheet opened from the strength picker and from the cardio picker
- **When** the member opens each and chooses Cardio in the first
- **Then** the first offers Fuerza and Cardio and Cardio hides muscle group and equipment, the second opens with Cardio fixed, and saving adds the new exercise to the routine or session being edited
- **Verification:** Web: Automated


#### EXC-044 · Each picker keeps to the kind of its context
- **Type:** Success
- **Given** the routine editor and the logger of strength and of cardio
- **When** the member opens the picker in each and searches remo
- **Then** the strength contexts list strength exercises only and the cardio contexts list cardio exercises only, with the own exercises marked as propios
- **Verification:** Web: Automated


#### EXC-045 · The library filters by kind and shows the cardio detail
- **Type:** Success
- **Given** the exercise library with catalog and own exercises of both kinds
- **When** the member filters by Cardio and opens Correr
- **Then** the list shows only cardio exercises with their kind, the detail shows the sessions, the duration and the distance and «Sin registro» when there is none, and no best set
- **Verification:** Web: Automated

## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.8.0 | v0.8.0 | Delivery | EXC-001, EXC-002, EXC-003, EXC-004, EXC-005, EXC-006, EXC-007, EXC-008, EXC-009, EXC-010, EXC-011, EXC-012, EXC-013, EXC-014, EXC-015, EXC-016, EXC-017, EXC-018, EXC-019, EXC-020, EXC-021, EXC-022, EXC-023, EXC-024, EXC-025, EXC-026, EXC-027, EXC-028, EXC-029, EXC-030, EXC-031, EXC-032, EXC-033, EXC-034, EXC-035, EXC-036, EXC-R01, EXC-R02, EXC-R03, EXC-R04, EXC-R05, EXC-R06, EXC-R07 |
| v0.9.0 | v0.9.0 | Delivery | EXC-005, EXC-037, EXC-038, EXC-039, EXC-040, EXC-041, EXC-042, EXC-043, EXC-044, EXC-045, EXC-R01, EXC-R08 |
| v0.9.2 | v0.9.2 | Delivery | EXC-R01, EXC-R05, EXC-R06 |
