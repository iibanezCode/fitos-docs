# NAV — Shell and Hoy

## NAV

### NAV-R01 · Authenticated shell
- **Delta:** new
- **Statement:** The shell MUST show a sidebar from 1024 px, an icon rail from 768 to 1023 px and a bottom bar below 768 px, with Hoy, Entreno and Progreso and Ajustes opened from the profile.

#### NAV-001 · Sidebar from 1024 px
- **Delta:** new
- **Type:** Success
- **Given** a signed-in member on a 1280 px screen
- **When** the member opens the app
- **Then** the sidebar shows Hoy, Entreno and Progreso and the profile opens Ajustes
- **Verification:** Web: Manual

#### NAV-002 · Icon rail from 768 to 1023 px
- **Delta:** new
- **Type:** Success
- **Given** a signed-in member on a 768 px screen
- **When** the member opens the app
- **Then** an icon rail shows the three tabs
- **Verification:** Web: Manual

#### NAV-003 · Bottom bar below 768 px
- **Delta:** new
- **Type:** Success
- **Given** a signed-in member on a 390 px screen
- **When** the member opens the app
- **Then** a bottom bar shows the three tabs
- **Verification:** Web: Manual

### NAV-R02 · Tab state
- **Delta:** new
- **Statement:** Each tab MUST keep its own stack and scroll, in-tab state MUST be addressable by URL, and the logger MUST hide the bottom bar while a draft is open.

#### NAV-004 · Each tab keeps its stack and scroll
- **Delta:** new
- **Type:** Success
- **Given** a member who scrolled one tab and opened a detail in another
- **When** the member switches between tabs
- **Then** each tab returns to its own place
- **Verification:** Web: Manual

#### NAV-005 · The segment is addressable by URL
- **Delta:** new
- **Type:** Success
- **Given** a member on Entreno
- **When** the member opens ?segmento=sesiones and reloads
- **Then** Sesiones is shown both times
- **Verification:** Web: Automated

#### NAV-006 · The logger hides the bottom bar and the detail keeps it
- **Delta:** new
- **Type:** Success
- **Given** a member with a draft on a 390 px screen
- **When** the member opens the logger and then a finished session
- **Then** the logger hides the bottom bar and the finished session detail shows it
- **Verification:** Web: Manual

### NAV-R03 · Hoy
- **Delta:** new
- **Statement:** Hoy MUST show the header, the Entreno and Progreso tiles and today's timeline; the empty state with the shortcut Crear tu primera rutina MUST appear only while the member has no completed sessions.

#### NAV-007 · Hoy shows the empty state before any session
- **Delta:** new
- **Type:** Success
- **Given** a member with no completed sessions
- **When** the member opens Hoy
- **Then** the empty state shows the shortcut Crear tu primera rutina
- **Verification:** Web: Manual

#### NAV-008 · Hoy says there are no sessions today
- **Delta:** new
- **Type:** Success
- **Given** a member with completed sessions but none today
- **When** the member opens Hoy
- **Then** the timeline shows a short «sin sesiones hoy» line and not the empty state
- **Verification:** Web: Manual

#### NAV-009 · Hoy lists today's completed sessions
- **Delta:** new
- **Type:** Success
- **Given** a member who finished a session today
- **When** the member opens Hoy
- **Then** the timeline lists that session and the tiles show the weekly figures
- **Verification:** Web: Automated

### NAV-R04 · Design gates
- **Delta:** new
- **Statement:** Each new screen MUST have an accepted concept at 390 and 1280 px in light and dark, using semantic tokens, showing empty, loading, error and saved states, with Spanish copy at final length and any deviation from DESIGN.md recorded.

#### NAV-010 · Every new screen has an accepted concept
- **Delta:** new
- **Type:** Success
- **Given** the screens built by this propose
- **When** the concepts are reviewed against the design gates
- **Then** each concept meets the gates and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual
