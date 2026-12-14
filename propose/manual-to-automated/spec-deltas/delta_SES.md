# SES

## SES


#### SES-004 · A draft saved on one device resumes on another
- **Delta:** modified
- **Requirement:** SES-R01
- **Type:** Success
- **Priority:** High
- **Given** a draft saved from device A
- **When** the member opens device B
- **Then** device B loads the same draft and version
- **Verification:** Backend: Automated · Web: Automated

#### SES-017 · Add set copies the previous set
- **Delta:** modified
- **Requirement:** SES-R04
- **Type:** Success
- **Given** a member logging an exercise with one set in a browser in en-US
- **When** the member adds a set and types «52,5» in the weight
- **Then** the new set copies reps and load of the previous set, weight takes the comma and shows «52,5», and reps use a numeric keypad with no steppers
- **Verification:** Web: Automated

#### SES-041 · The free session screens work at three widths
- **Delta:** modified
- **Requirement:** SES-R05
- **Type:** Success
- **Given** a member starting a free session
- **When** the member opens the hero, the empty logger, the picker, a logger with series and the finish summary at 1280, 768, 390 and 360 px in light and dark and scrolls to the top, the middle and the end
- **Then** the layout follows the shell patterns, the logger hides the bottom bar, the fixed Terminar and Descartar bar never covers Añadir serie, Añadir ejercicio or the Peso, Reps and Completada labels, the labels sit in one aligned row per series, Descartar is secondary and not the primary green, and nothing is clipped
- **Verification:** Web: Automated
