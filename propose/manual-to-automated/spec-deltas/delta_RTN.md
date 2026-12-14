# RTN

## RTN


#### RTN-010 · The routine cards have no overflow menu
- **Delta:** modified
- **Requirement:** RTN-R02
- **Type:** Success
- **Given** a member viewing Rutinas with active routines
- **When** the member looks at the cards
- **Then** no card has an overflow menu and the actions of a routine are offered in its detail, as RTN-017 describes
- **Verification:** Web: Automated

#### RTN-019 · The lifecycle screens work at three widths
- **Delta:** modified
- **Requirement:** RTN-R03
- **Type:** Success
- **Given** a member with active and archived routines
- **When** the member opens the routine list, a detail, the delete confirmation and the archived view at 1280, 768 and 390 px in light and dark
- **Then** the layout follows the shell patterns, the actions are reachable on mobile, the Archivada label keeps its distance from Restaurar, Editar is a button like the other actions and nothing is clipped
- **Verification:** Web: Automated

#### RTN-034 · The cardio routine screens work at three widths
- **Delta:** modified
- **Requirement:** RTN-R05
- **Type:** Success
- **Given** a member editing a cardio routine
- **When** the member opens the editor, the cardio picker and the detail at 1280, 768 and 390 px in light and dark and at 200% zoom
- **Then** the layout follows the shell patterns, the picker offers Crear ejercicio de cardio wherever it says the member can create one, and nothing is clipped
- **Verification:** Web: Automated
