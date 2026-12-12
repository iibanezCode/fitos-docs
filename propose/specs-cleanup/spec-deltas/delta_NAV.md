# NAV — Shell and Hoy

## NAV

#### NAV-010 · Every new screen has an accepted concept
- **Delta:** modified
- **Requirement:** NAV-R04
- **Reason:** Neutral wording: no reference to the propose that built the screens.
- **Type:** Success
- **Given** every screen with a concept file under docs/design/concepts, each with its own concept file
- **When** the concepts are reviewed against the design gates
- **Then** each concept meets the gates and DESIGN.md generatedConcepts lists it with its own line per file, with folder, file, screen, widths and acceptance date, and a folder line alone is not enough
- **Verification:** Web: Manual

#### NAV-016 · The new Progreso screens have accepted concepts
- **Delta:** modified
- **Requirement:** NAV-R04
- **Reason:** Neutral wording.
- **Type:** Success
- **Given** the Cuerpo screen and the Entreno segment of Progreso, each with its concept file
- **When** the concepts of Cuerpo and of the Entreno segment of Progreso are reviewed against the design gates
- **Then** each meets the gates, the week summary, the target sheet and the Hoy changes are drawn inside them and both are listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual

#### NAV-025 · The exercise and free session screens have accepted concepts
- **Delta:** modified
- **Requirement:** NAV-R06
- **Reason:** Neutral wording.
- **Type:** Success
- **Priority:** High
- **Given** the exercise creation sheet, the library and the detail, and the free session screens, each with its concept file
- **When** the concepts of the creation sheet in the picker, the library and the detail, and of the Entreno libre hero, the empty logger and the finish summary with Guardar como rutina are reviewed against the design gates
- **Then** each meets the gates at 390 and 1280 px in light and dark with empty, loading, error and saved states and Spanish copy at final length, and all are listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual

#### NAV-030 · The cardio screens have accepted concepts
- **Delta:** modified
- **Requirement:** NAV-R06
- **Reason:** Neutral wording.
- **Type:** Success
- **Priority:** High
- **Given** the cardio screens, each with its concept file
- **When** the concepts of the cardio logger with its stopwatch states and the manual form, of the History row, the cardio detail and the Progreso Cardio block, and of the cardio routine editor, the cardio picker and the Registrar cardio entry in Entreno are reviewed against the design gates
- **Then** each meets the gates at 390 and 1280 px in light and dark with empty, running, paused, saved, error and conflict states where they apply and Spanish copy at final length, and the manifest of docs/design/concepts/07 records the acceptance of the product owner
- **Verification:** Web: Manual

#### NAV-026 · The hero opens the cardio logger
- **Delta:** modified
- **Requirement:** NAV-R06
- **Reason:** Differentiated from CAR-032: the no-draft rule lives only in CAR-032, this case keeps the route and the bottom bar.
- **Type:** Success
- **Priority:** High
- **Given** a member with routines and no draft
- **When** the member opens Entreno and taps Registrar cardio
- **Then** the cardio logger opens at its own route inside Entreno with the bottom bar hidden only once a draft exists
- **Verification:** Web: Automated
