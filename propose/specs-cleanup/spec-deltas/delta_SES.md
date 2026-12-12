# SES — Session logging

## SES

### SES-R01 · Session draft
- **Delta:** modified
- **Reason:** Evidence refreshed to the cardio draft (statement unchanged).
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/workouts/service.py:61 · start
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/workouts/service.py:18 · current_draft
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/routines/snapshot.py:7 · start_from_routine

#### SES-003 · Starting a routine with a draft asks what to do
- **Delta:** modified
- **Requirement:** SES-R01
- **Reason:** Wording unified with the labels of the sheet and the case differentiated by origin: SES-039 is the free session, CAR-042 the cardio logger.
- **Type:** Success
- **Given** a member with a draft who starts a routine
- **When** the web asks
- **Then** a sheet offers Continuar, Descartar y empezar and Cancelar
- **Verification:** Web: Automated
