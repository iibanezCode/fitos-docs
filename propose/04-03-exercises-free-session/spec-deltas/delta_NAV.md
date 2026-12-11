# NAV — Shell and Hoy

## NAV

### NAV-R06 · Entreno entry points
- **Delta:** new
- **Statement:** Entreno MUST offer Entreno libre as a secondary action of the hero when there is no draft and in the empty state next to Crear rutina, MUST show only Continuar sesión in the hero while a draft exists, and MUST link the exercise library from Rutinas; the library MUST NOT be a segment, a bottom-bar destination or a top-bar item.

#### NAV-021 · The hero starts a free session
- **Delta:** new
- **Requirement:** NAV-R06
- **Type:** Success
- **Priority:** High
- **Given** a member with routines and no draft
- **When** the member opens Entreno and taps Entreno libre
- **Then** the hero shows Empezar for the most recent routine as the primary action and Entreno libre as the secondary one, the tap starts a draft without a routine and opens the logger
- **Verification:** Web: Automated

#### NAV-022 · With a draft the hero offers only to continue
- **Delta:** new
- **Requirement:** NAV-R06
- **Type:** Success
- **Given** a member with a draft, free or from a routine
- **When** the member opens Entreno
- **Then** the hero shows Sesión en curso with Continuar sesión and no Entreno libre
- **Verification:** Web: Automated

#### NAV-023 · The empty state offers a free session
- **Delta:** new
- **Requirement:** NAV-R06
- **Type:** Success
- **Priority:** High
- **Given** a member without routines and without a draft
- **When** the member opens Entreno
- **Then** the empty state offers Crear rutina and Entreno libre and the second starts a free session
- **Verification:** Web: Automated

#### NAV-024 · Rutinas links to the library and it is not a destination
- **Delta:** new
- **Requirement:** NAV-R06
- **Type:** Success
- **Given** a member in Entreno on a 390 px screen
- **When** the member opens Rutinas and follows Biblioteca de ejercicios
- **Then** the library opens at its own route inside Entreno, Rutinas and Sesiones stay the only segments and the bottom bar keeps its four tabs
- **Verification:** Web: Automated

#### NAV-025 · The exercise and free session screens have accepted concepts
- **Delta:** new
- **Requirement:** NAV-R06
- **Type:** Success
- **Priority:** High
- **Given** the screens built by this propose
- **When** the concepts of the creation sheet in the picker, the library and the detail, and of the Entreno libre hero, the empty logger and the finish summary with Guardar como rutina are reviewed against the design gates
- **Then** each meets the gates at 390 and 1280 px in light and dark with empty, loading, error and saved states and Spanish copy at final length, and all are listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual
