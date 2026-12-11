# NAV — Shell and Hoy

## NAV

### NAV-R06 · Entreno entry points
- **Delta:** modified
- **Statement:** Entreno MUST offer Entreno libre and Registrar cardio as secondary actions of the hero when there is no draft and in the empty state next to Crear rutina, MUST show only Continuar sesión in the hero while a draft exists, whichever kind it is, and MUST link the exercise library from Rutinas; the library MUST NOT be a segment, a bottom-bar destination or a top-bar item.

#### NAV-021 · The hero starts a free session
- **Delta:** modified
- **Requirement:** NAV-R06
- **Type:** Success
- **Priority:** High
- **Given** a member with routines and no draft
- **When** the member opens Entreno and taps Entreno libre
- **Then** the hero shows Empezar for the most recent routine as the primary action and Entreno libre and Registrar cardio as the secondary ones, the tap on Entreno libre starts a draft without a routine and opens the logger
- **Verification:** Web: Automated

#### NAV-023 · The empty state offers a free session
- **Delta:** modified
- **Requirement:** NAV-R06
- **Type:** Success
- **Priority:** High
- **Given** a member without routines and without a draft
- **When** the member opens Entreno
- **Then** the empty state offers Crear rutina, Entreno libre and Registrar cardio and the second starts a free session
- **Verification:** Web: Automated

#### NAV-026 · The hero opens the cardio logger
- **Delta:** new
- **Requirement:** NAV-R06
- **Type:** Success
- **Priority:** High
- **Given** a member with routines and no draft
- **When** the member opens Entreno and taps Registrar cardio
- **Then** the cardio logger opens at its own route inside Entreno with the bottom bar hidden only once a draft exists, and no draft is created by the tap
- **Verification:** Web: Automated

#### NAV-027 · With a cardio draft the hero offers only to continue
- **Delta:** new
- **Requirement:** NAV-R06
- **Type:** Success
- **Given** a member with a cardio draft
- **When** the member opens Entreno
- **Then** the hero shows Sesión de cardio en curso with Continuar sesión, which opens the cardio logger, and neither Entreno libre nor Registrar cardio
- **Verification:** Web: Automated

#### NAV-028 · The empty state offers cardio
- **Delta:** new
- **Requirement:** NAV-R06
- **Type:** Success
- **Given** a member without routines and without a draft
- **When** the member opens Entreno and taps Registrar cardio
- **Then** the cardio logger opens and the empty state keeps Crear rutina and Entreno libre
- **Verification:** Web: Automated

#### NAV-029 · Hoy lists a cardio session
- **Delta:** new
- **Requirement:** NAV-R06
- **Type:** Success
- **Priority:** High
- **Given** a member with a strength session and the cardio session Cardio 11 dic of 32 minutes and 5,00 km today
- **When** the member opens Hoy
- **Then** the timeline lists both as sessions of the day, the cardio one with its name, «Cardio», «32 min» and «5,00 km», and the empty-state shortcut is not shown
- **Verification:** Web: Automated

#### NAV-030 · The cardio screens have accepted concepts
- **Delta:** new
- **Requirement:** NAV-R06
- **Type:** Success
- **Priority:** High
- **Given** the screens built by this propose
- **When** the concepts of the cardio logger with its stopwatch states and the manual form, of the History row, the cardio detail and the Progreso Cardio block, and of the cardio routine editor, the cardio picker and the Registrar cardio entry in Entreno are reviewed against the design gates
- **Then** each meets the gates at 390 and 1280 px in light and dark with empty, running, paused, saved, error and conflict states where they apply and Spanish copy at final length, and the manifest of docs/design/concepts/07 records the acceptance of the product owner
- **Verification:** Web: Manual
