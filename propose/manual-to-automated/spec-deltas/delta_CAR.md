# CAR

## CAR


#### CAR-043 · The cardio screens work at three widths
- **Delta:** modified
- **Requirement:** CAR-R07
- **Type:** Success
- **Given** a member logging cardio
- **When** the member opens the logger in each state, with a version conflict and with a network error, the manual form and the finish summary at 1280, 768, 390 and 360 px in light and dark and at 200% zoom
- **Then** the layout follows the shell patterns, the logger hides the bottom bar, the time and the primary action stay reachable, the fixed bar and the conflict notice never cover the stopwatch, the digits keep clear of Iniciar and Pausar, Descartar sesión and Confirmar descarte are secondary and not the primary green, and nothing is clipped
- **Verification:** Web: Automated
