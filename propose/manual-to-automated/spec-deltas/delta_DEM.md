# DEM

## DEM


#### DEM-009 · The script seeds the running stack
- **Delta:** modified
- **Requirement:** DEM-R05
- **Type:** Success
- **Given** the stack is running from the infra repository and the README documents the script
- **When** the person runs the script, then signs in on the web with the documented credentials and opens Hoy, Entreno, Progreso and Nutrición
- **Then** the script succeeds without the permission variable being set in the stack's environment, and the four tabs show routines, history, progress and nutrition data for the demo member
- **Verification:** Infra: Automated
