# CAR — Cardio

## CAR

### CAR-R07 · Cardio logger
- **Delta:** modified
- **Statement:** Registrar cardio in Entreno MUST open the cardio logger, which MUST offer a stopwatch mode and a manual mode, start a draft only when the member chooses the first activity in stopwatch mode, show the time of a running entry from the server marks in a timer with large figures and a running indicator, autosave the draft, explain a save failure with a retry, keep the unsaved input on a version conflict and offer the latest version, allow a next entry, let the member adjust the duration when finishing, ask for confirmation before discarding and show targets when the draft comes from a cardio routine; leaving stopwatch mode MUST also leave its focused view.

#### CAR-048 · The stopwatch reads as a running timer
- **Delta:** new
- **Requirement:** CAR-R07
- **Type:** Success
- **Given** a cardio draft with a running entry, a paused entry, and a member who switches to the manual mode while the stopwatch view is focused
- **When** the logger renders each
- **Then** the running time is a timer with tabular Fraunces figures inside a carved frame and a running indicator named «En marcha», the paused one shows «En pausa» without the indicator, and switching to manual leaves the focused view and shows the bottom bar again
- **Verification:** Web: Automated
