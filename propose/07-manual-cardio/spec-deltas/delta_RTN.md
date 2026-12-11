# RTN — Catalog and routines

## RTN

### RTN-R01 · Exercise catalog
- **Delta:** modified
- **Statement:** The catalog MUST offer about 60 strength exercises and six cardio exercises with Spanish names and stable English slugs, keep muscle group and equipment without exposing them, and match searches ignoring letter case but not accents.

### RTN-R05 · Routines of one kind
- **Delta:** new
- **Statement:** A routine MUST be of one kind, strength or cardio, chosen when it is created and never changed; a cardio routine MUST accept only cardio exercises and each item MUST have a duration target of 1 minute to 24 hours or a distance target of 0.01 to 1000 km, at least one of them; a strength routine MUST NOT accept cardio exercises; starting a cardio routine MUST open the cardio logger, duplicating MUST keep the kind and the targets, and a cardio session MUST NOT be saved as a routine.

#### RTN-026 · A member creates a cardio routine
- **Delta:** new
- **Requirement:** RTN-R05
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member with the exercises Correr and Caminar
- **When** the member saves the cardio routine Rodaje suave with Correr targeting 1800 s and 5 km and Caminar targeting 600 s
- **Then** the response is 201 with kind cardio, two items in order with their targets, sets and reps null and the exercise names, and it is listed with kind cardio
- **Verification:** Backend: Automated

#### RTN-027 · A cardio item needs a valid target
- **Delta:** new
- **Requirement:** RTN-R05
- **Type:** Failure
- **Priority:** High
- **Given** a signed-in member
- **When** the member saves a cardio routine with an item with no target, with 59 s, with 0 km and with 5.123 km
- **Then** each answer is 422 invalid_target naming the item, the field and the code required, range, range and decimals, and nothing is created
- **Verification:** Backend: Automated

#### RTN-028 · A routine accepts only exercises of its kind
- **Delta:** new
- **Requirement:** RTN-R05
- **Type:** Failure
- **Priority:** High
- **Given** a member with a strength routine and a cardio routine
- **When** the member creates or saves a cardio routine with Press banca and a strength routine with Correr, and creates a routine without a kind
- **Then** the first two answer 422 wrong_kind with the exercise and the routine without a kind is created as strength
- **Verification:** Backend: Automated

#### RTN-029 · The kind of a routine cannot change and a duplicate keeps it
- **Delta:** new
- **Requirement:** RTN-R05
- **Type:** Success
- **Given** a cardio routine Rodaje suave
- **When** the member saves it with the kind strength and then duplicates it
- **Then** the save answers 422 kind_not_editable and the duplicate is a new active cardio routine named Rodaje suave (copia) with the same items and targets
- **Verification:** Backend: Automated

#### RTN-030 · A cardio session is not saved as a routine
- **Delta:** new
- **Requirement:** RTN-R05
- **Type:** Failure
- **Given** a finished cardio session
- **When** the member saves it as a routine
- **Then** the response is 422 unsupported_kind and no routine is created
- **Verification:** Backend: Automated

#### RTN-031 · The editor asks for the kind and the targets
- **Delta:** new
- **Requirement:** RTN-R05
- **Type:** Success
- **Priority:** High
- **Given** a member opening Crear rutina
- **When** the member chooses Cardio, adds Correr, enters 30 minutes and 5,00 km, adds Caminar with 10 minutes and saves
- **Then** the kind is asked first with Fuerza and Cardio, the cardio editor shows Duración objetivo (min) and Distancia objetivo (km) per item and the cardio picker, an item with no target shows its message, and the saved routine opens in Rutinas with kind Cardio
- **Verification:** Web: Automated

#### RTN-032 · Rutinas shows the kind of each routine
- **Delta:** new
- **Requirement:** RTN-R05
- **Type:** Success
- **Given** a member with a strength routine and a cardio routine
- **When** the member opens Rutinas and the detail of the cardio routine
- **Then** each row shows its kind, the detail shows the targets «30 min · 5,00 km» and «10 min» and offers the same actions as any routine
- **Verification:** Web: Automated

#### RTN-033 · Starting a cardio routine opens the cardio logger
- **Delta:** new
- **Requirement:** RTN-R05
- **Type:** Success
- **Priority:** High
- **Given** a member with the cardio routine Rodaje suave and no draft
- **When** the member taps Empezar in Rutinas
- **Then** one request starts a cardio draft from the routine and the cardio logger opens with its entries and targets
- **Verification:** Web: Automated

#### RTN-034 · The cardio routine screens work at three widths
- **Delta:** new
- **Requirement:** RTN-R05
- **Type:** Success
- **Given** a member editing a cardio routine
- **When** the member opens the editor, the cardio picker and the detail at 1280, 768 and 390 px in light and dark and at 200% zoom
- **Then** the layout follows the shell patterns and nothing is clipped
- **Verification:** Web: Manual
