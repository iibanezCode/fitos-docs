# RTN — Routines

## RTN

#### RTN-019 · The lifecycle screens work at three widths
- **Delta:** modified
- **Requirement:** RTN-R03
- **Type:** Success
- **Given** a member with active and archived routines
- **When** the member opens the routine list, a detail, the delete confirmation and the archived view at 1280, 768 and 390 px in light and dark
- **Then** the layout follows the shell patterns, the actions are reachable on mobile, the Archivada label keeps its distance from Restaurar, Editar is a button like the other actions and nothing is clipped
- **Verification:** Web: Manual

#### RTN-034 · The cardio routine screens work at three widths
- **Delta:** modified
- **Requirement:** RTN-R05
- **Type:** Success
- **Given** a member editing a cardio routine
- **When** the member opens the editor, the cardio picker and the detail at 1280, 768 and 390 px in light and dark and at 200% zoom
- **Then** the layout follows the shell patterns, the picker offers Crear ejercicio de cardio wherever it says the member can create one, and nothing is clipped
- **Verification:** Web: Manual

#### RTN-035 · The cardio picker creates an exercise
- **Delta:** new
- **Requirement:** RTN-R05
- **Type:** Success
- **Given** a member in the cardio picker of the routine editor
- **When** the member presses Crear ejercicio de cardio, names it «Remo en el río» and saves
- **Then** the creation sheet opens with the kind cardio fixed, the saved exercise is created as a custom cardio exercise and it is selected in the picker
- **Verification:** Web: Automated
