# NAV — Shell and Hoy

## NAV

### NAV-R01 · Authenticated shell
- **Delta:** modified
- **Statement:** The shell MUST show a sidebar from 1024 px, an icon rail from 768 to 1023 px and a bottom bar below 768 px, with Hoy, Entreno, Progreso and Nutrición, the fourth tab defined in NUT-R06, and Ajustes opened from the profile.

#### NAV-001 · Sidebar from 1024 px
- **Delta:** modified
- **Type:** Success
- **Given** a signed-in member on a 1280 px screen
- **When** the member opens the app
- **Then** the sidebar shows Hoy, Entreno, Progreso and Nutrición and the profile opens Ajustes
- **Verification:** Web: Manual


#### NAV-002 · Icon rail from 768 to 1023 px
- **Delta:** modified
- **Type:** Success
- **Given** a signed-in member on a 768 px screen
- **When** the member opens the app
- **Then** an icon rail shows the four tabs
- **Verification:** Web: Manual


#### NAV-003 · Bottom bar below 768 px
- **Delta:** modified
- **Type:** Success
- **Given** a signed-in member on a 390 px screen
- **When** the member opens the app
- **Then** a bottom bar shows the four tabs
- **Verification:** Web: Manual
