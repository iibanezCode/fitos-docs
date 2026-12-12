# CAR — Cardio

## CAR

#### CAR-043 · The cardio screens work at three widths
- **Delta:** modified
- **Requirement:** CAR-R07
- **Type:** Success
- **Given** a member logging cardio
- **When** the member opens the logger in each state, with a version conflict and with a network error, the manual form and the finish summary at 1280, 768, 390 and 360 px in light and dark and at 200% zoom
- **Then** the layout follows the shell patterns, the logger hides the bottom bar, the time and the primary action stay reachable, the fixed bar and the conflict notice never cover the stopwatch, the digits keep clear of Iniciar and Pausar, Descartar sesión and Confirmar descarte are secondary and not the primary green, and nothing is clipped
- **Verification:** Web: Manual

#### CAR-046 · The save state tells the truth
- **Delta:** new
- **Requirement:** CAR-R07
- **Type:** Failure
- **Given** a member logging cardio whose save fails with a network error
- **When** the member types a value
- **Then** the screen shows «No guardado» with a retry and never «Guardado» while the last save failed, and shows «Guardado» again after a retry succeeds
- **Verification:** Web: Automated

#### CAR-047 · Ver en Historial opens the Sesiones segment
- **Delta:** new
- **Requirement:** CAR-R07
- **Type:** Success
- **Given** a member who has just saved a cardio session by the logger or by the manual form
- **When** the member presses Ver en Historial
- **Then** Entreno opens on its Sesiones segment with the new session listed, and the address is the canonical route of that segment
- **Verification:** Web: Automated
