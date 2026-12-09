# NAV — Shell and Hoy

## NAV

### NAV-R05 · Color scheme
- **Delta:** new
- **Statement:** When no saved member theme is active, the web MUST follow the system color scheme, using dark semantic tokens when the system prefers dark and light tokens otherwise. A signed-in member's saved light or dark choice takes precedence as specified by ACC-R03.

#### NAV-011 · Public screens follow the system scheme
- **Delta:** new
- **Requirement:** NAV-R05
- **Type:** Success
- **Given** a visitor without an active saved member theme
- **When** the visitor opens the public web with the system set to dark and then to light
- **Then** the public screens use dark tokens when the system prefers dark and light tokens when it prefers light
- **Verification:** Web: Automated · Web: Manual
