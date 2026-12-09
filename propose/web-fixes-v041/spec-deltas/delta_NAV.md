# NAV — Shell and Hoy

## NAV

### NAV-R05 · Color scheme
- **Delta:** new
- **Statement:** The web MUST follow the system color scheme, using the dark semantic tokens when the system prefers dark and the light tokens otherwise.

#### NAV-011 · The shell follows the system scheme
- **Delta:** new
- **Requirement:** NAV-R05
- **Type:** Success
- **Given** a signed-in member
- **When** the member opens the app with the system set to dark and then to light
- **Then** the shell uses the dark tokens when the system prefers dark and the light tokens when it prefers light
- **Verification:** Web: Automated · Web: Manual
