# EXC — Exercise library

## EXC

### EXC-R01 · Custom exercises
- **Delta:** modified
- **Statement:** A member MUST be able to create a custom exercise with a name, a type that is strength or cardio and never changes afterwards and, for a strength exercise only, an optional muscle group and an optional equipment from the allowed lists; a custom exercise MUST be saved as the member's own, MUST appear in their picker, library and routines and sessions, MUST be visible only to its owner and MUST never be offered to or editable by another member.

#### EXC-005 · An invalid custom exercise is rejected
- **Delta:** modified
- **Requirement:** EXC-R01
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves an empty name, a name of 81 characters, the muscle group wings, the equipment rope or the kind yoga
- **Then** each response is 422 invalid_exercise naming the field and its code required, too_long or invalid_value, and nothing is created
- **Verification:** Backend: Automated

### EXC-R08 · Cardio exercises
- **Delta:** new
- **Statement:** The catalog MUST include six cardio exercises (Correr, Caminar, Bicicleta, Remo, Elíptica and Natación) with stable slugs, a member MUST be able to create, edit, archive, restore and delete custom cardio exercises under the same name, privacy and archive rules as strength exercises but with no muscle group and no equipment; the picker MUST offer only strength exercises unless the cardio kind is asked for, and the library MUST filter by kind; a cardio exercise MUST NOT be accepted by strength routines and drafts nor a strength exercise by cardio ones; the detail of a cardio exercise MUST summarize its sessions, duration and distance with «Sin registro» for what is missing, and the web MUST offer the kind in the creation sheet and keep each picker to the kind of its context.

#### EXC-037 · The catalog has six cardio exercises
- **Delta:** new
- **Requirement:** EXC-R08
- **Type:** Success
- **Priority:** High
- **Given** the seeded catalog
- **When** a member lists the library with the kind cardio
- **Then** the items are Correr (running), Caminar (walking), Bicicleta (cycling), Remo (rowing), Elíptica (elliptical) and Natación (swimming) ordered by name, each with kind cardio, custom false, muscle group null and equipment null, the strength exercises keep their slugs and the slugs are unique
- **Verification:** Backend: Automated

#### EXC-038 · A member creates a custom cardio exercise
- **Delta:** new
- **Requirement:** EXC-R08
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member
- **When** the member saves the name Remo en el río with the kind cardio
- **Then** the response is 201 with a custom exercise with slug null, kind cardio, archived false, muscle group null and equipment null, it appears in the cardio picker and in the library and not in the strength picker
- **Verification:** Backend: Automated

#### EXC-039 · A cardio exercise takes no muscle group and keeps its kind
- **Delta:** new
- **Requirement:** EXC-R08
- **Type:** Failure
- **Given** a signed-in member with the custom cardio exercise Remo en el río
- **When** the member creates a cardio exercise with the muscle group back, and edits Remo en el río with the kind strength
- **Then** both answer 422 invalid_exercise, the first with the field muscle_group and the code not_applicable and the second with the field kind and the code invalid_value, and nothing changes
- **Verification:** Backend: Automated

#### EXC-040 · The picker offers one kind at a time
- **Delta:** new
- **Requirement:** EXC-R08
- **Type:** Success
- **Priority:** High
- **Given** a member with the custom cardio exercise Remo en el río and the custom strength exercise Remo Pendlay
- **When** the member searches remo with no kind, with the kind cardio and with the kind run, and lists the library with the kind strength
- **Then** the first lists the strength exercises including Remo Pendlay and none of cardio, the second lists Remo and Remo en el río, the third answers 422 invalid_request and the library lists no cardio exercise
- **Verification:** Backend: Automated

#### EXC-041 · A used cardio exercise is archived and an unused one deleted
- **Delta:** new
- **Requirement:** EXC-R08
- **Type:** Success
- **Priority:** High
- **Given** the custom cardio exercises Remo en el río used by a finished cardio session, Pista de atletismo used only by a cardio routine and Senderismo used by nothing
- **When** the member deletes each
- **Then** the first two answer outcome archived and stay in their session and routine, the third answers outcome deleted and its name is free, and the archived ones cannot be added to a routine or a draft and can be restored
- **Verification:** Backend: Automated

#### EXC-042 · The detail of a cardio exercise summarizes its sessions
- **Delta:** new
- **Requirement:** EXC-R08
- **Type:** Success
- **Given** a member with Correr in two cardio sessions of 1800 s with 5 km and 2400 s with no distance, and Natación never done
- **When** the member reads the detail of each
- **Then** Correr has 2 sessions, duration 4200 s, distance 5.00 km and the last entry, Natación has 0 sessions and null duration, distance and last, and neither has a best set
- **Verification:** Backend: Automated

#### EXC-043 · The creation sheet offers the kind
- **Delta:** new
- **Requirement:** EXC-R08
- **Type:** Success
- **Priority:** High
- **Given** the creation sheet opened from the strength picker and from the cardio picker
- **When** the member opens each and chooses Cardio in the first
- **Then** the first offers Fuerza and Cardio and Cardio hides muscle group and equipment, the second opens with Cardio fixed, and saving adds the new exercise to the routine or session being edited
- **Verification:** Web: Automated

#### EXC-044 · Each picker keeps to the kind of its context
- **Delta:** new
- **Requirement:** EXC-R08
- **Type:** Success
- **Given** the routine editor and the logger of strength and of cardio
- **When** the member opens the picker in each and searches remo
- **Then** the strength contexts list strength exercises only and the cardio contexts list cardio exercises only, with the own exercises marked as propios
- **Verification:** Web: Automated

#### EXC-045 · The library filters by kind and shows the cardio detail
- **Delta:** new
- **Requirement:** EXC-R08
- **Type:** Success
- **Given** the exercise library with catalog and own exercises of both kinds
- **When** the member filters by Cardio and opens Correr
- **Then** the list shows only cardio exercises with their kind, the detail shows the sessions, the duration and the distance and «Sin registro» when there is none, and no best set
- **Verification:** Web: Automated
