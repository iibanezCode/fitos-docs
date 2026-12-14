# NAV

## NAV

### NAV-R08 · Shell controls are styled and reachable
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** Cerrar sesión MUST be a styled secondary button of at least 44 px at the end of Ajustes and nowhere else, and every button and link the member presses MUST be at least 44 px to touch (the Cuerpo and Entreno links of Progreso, the inline links of the screens and Editar in a routine included), with no inline link squeezed between two buttons.
- **Evidence** (internal):
  - fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/shell/Shell.tsx:17 · Shell
  - fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/account/SignOut.tsx:13 · SignOut

#### NAV-001 · Sidebar from 1024 px
- **Delta:** modified
- **Requirement:** NAV-R01
- **Type:** Success
- **Given** a signed-in member on a 1280 px screen
- **When** the member opens the app
- **Then** the sidebar shows Hoy, Entreno, Progreso and Nutrición and nothing else, and the profile in the top bar opens Ajustes
- **Verification:** Web: Automated

#### NAV-002 · Icon rail from 768 to 1023 px
- **Delta:** modified
- **Requirement:** NAV-R01
- **Type:** Success
- **Given** a signed-in member on a 768 px screen
- **When** the member opens the app
- **Then** an icon rail shows the four tabs
- **Verification:** Web: Automated

#### NAV-003 · Bottom bar below 768 px
- **Delta:** modified
- **Requirement:** NAV-R01
- **Type:** Success
- **Given** a signed-in member on a 390 px screen
- **When** the member opens the app
- **Then** a bottom bar shows the four tabs
- **Verification:** Web: Automated

#### NAV-004 · Each tab keeps its stack and scroll
- **Delta:** modified
- **Requirement:** NAV-R02
- **Type:** Success
- **Given** a member who scrolled one tab and opened a detail in another
- **When** the member switches between tabs
- **Then** each tab returns to its own place
- **Verification:** Web: Automated

#### NAV-006 · The logger hides the bottom bar and the detail keeps it
- **Delta:** modified
- **Requirement:** NAV-R02
- **Type:** Success
- **Given** a member with a draft on a 390 px screen
- **When** the member opens the logger and then a finished session
- **Then** the logger hides the bottom bar and the finished session detail shows it
- **Verification:** Web: Automated

#### NAV-007 · Hoy shows the empty state before any session
- **Delta:** modified
- **Requirement:** NAV-R03
- **Type:** Success
- **Given** a member with no completed sessions
- **When** the member opens Hoy
- **Then** the empty state shows the shortcut Crear tu primera rutina
- **Verification:** Web: Automated

#### NAV-008 · Hoy says there are no sessions today
- **Delta:** modified
- **Requirement:** NAV-R03
- **Type:** Success
- **Given** a member with completed sessions but none today
- **When** the member opens Hoy
- **Then** the timeline shows a short «sin sesiones hoy» line and not the empty state
- **Verification:** Web: Automated

#### NAV-011 · Public screens use the last chosen theme
- **Delta:** modified
- **Requirement:** NAV-R05
- **Type:** Success
- **Given** a visitor whose browser has no theme cookie and one whose cookie holds dark, both with the system set to dark
- **When** each opens login and registro
- **Then** the first sees the light theme and the second the dark theme, whatever the system prefers
- **Verification:** Web: Automated

#### NAV-020 · The top bar fits at every width
- **Delta:** modified
- **Requirement:** NAV-R01
- **Type:** Success
- **Priority:** High
- **Given** a member at 390, 768 and 1280 px in light and dark
- **When** the member sees the top bar with Asistente, Comunidad, the bell and the profile
- **Then** all four controls are in the top bar at the three widths, each is visible, at least 44 px to touch, legible with an icon or avatar of at least 24 px and not overlapping, there is no horizontal scroll, and where labels do not fit the icon keeps an accessible name
- **Verification:** Web: Automated

#### NAV-035 · Cerrar sesión lives at the end of Ajustes
- **Delta:** modified
- **Requirement:** NAV-R08
- **Type:** Success
- **Given** a signed-in member on Hoy, Entreno and Ajustes at 390, 768 and 1280 px in light and dark
- **When** the member looks for Cerrar sesión and presses it
- **Then** it appears only at the end of Ajustes, as a secondary styled button of at least 44 px with the shell typography, Hoy and Entreno no longer show it at their foot, and pressing it ends the session
- **Verification:** Web: Automated

#### NAV-036 · Touch targets reach 44 px
- **Delta:** modified
- **Requirement:** NAV-R08
- **Type:** Success
- **Given** a member on Progreso, the routine list and detail, the concept screens and Ajustes at 390 px and at 200% zoom
- **When** the member measures the links and buttons of those screens
- **Then** the Cuerpo and Entreno links, the inline links and Editar measure at least 44 px in height and width, and Editar is a button in the action row, not an underlined link between buttons
- **Verification:** Web: Automated

#### NAV-047 · The bottom bar floats inside the safe area
- **Delta:** modified
- **Requirement:** NAV-R01
- **Type:** Success
- **Given** a member below 768 px
- **When** the shell renders and the member scrolls to the end of a long screen
- **Then** the bottom bar floats on its own layer with the safe-area inset, the active tab is carved, and the last content stays reachable above it
- **Verification:** Web: Automated

#### NAV-050 · The chosen theme is painted first
- **Delta:** modified
- **Requirement:** NAV-R05
- **Type:** Success
- **Priority:** High
- **Given** a member whose saved theme is dark on a browser with the system set to light and no cookie, and the same member after choosing light in Preferencias
- **When** the member opens Hoy, reloads and logs out
- **Then** the first load applies dark as soon as the profile arrives and stores it in the cookie, every later paint, login included, starts in the stored theme before hydration without showing the other, and after choosing light the cookie and the next paint are light
- **Verification:** Web: Automated

#### NAV-010 · Every new screen has an accepted concept
- **Delta:** modified
- **Requirement:** NAV-R04
- **Type:** Success
- **Given** every screen with a concept file under docs/design/concepts, each with its own concept file
- **When** the concepts are reviewed against the design gates
- **Then** each concept meets the gates and DESIGN.md generatedConcepts lists it with its own line per file, with folder, file, screen, widths and acceptance date, and a folder line alone is not enough
- **Verification:** Web: Automated

#### NAV-016 · The new Progreso screens have accepted concepts
- **Delta:** modified
- **Requirement:** NAV-R04
- **Type:** Success
- **Given** the Cuerpo screen and the Entreno segment of Progreso, each with its concept file
- **When** the concepts of Cuerpo and of the Entreno segment of Progreso are reviewed against the design gates
- **Then** each meets the gates, the week summary, the target sheet and the Hoy changes are drawn inside them and both are listed in DESIGN.md generatedConcepts
- **Verification:** Web: Automated

#### NAV-025 · The exercise and free session screens have accepted concepts
- **Delta:** modified
- **Requirement:** NAV-R06
- **Type:** Success
- **Priority:** High
- **Given** the exercise creation sheet, the library and the detail, and the free session screens, each with its concept file
- **When** the concepts of the creation sheet in the picker, the library and the detail, and of the Entreno libre hero, the empty logger and the finish summary with Guardar como rutina are reviewed against the design gates
- **Then** each meets the gates at 390 and 1280 px in light and dark with empty, loading, error and saved states and Spanish copy at final length, and all are listed in DESIGN.md generatedConcepts
- **Verification:** Web: Automated

#### NAV-030 · The cardio screens have accepted concepts
- **Delta:** modified
- **Requirement:** NAV-R06
- **Type:** Success
- **Priority:** High
- **Given** the cardio screens, each with its concept file
- **When** the concepts of the cardio logger with its stopwatch states and the manual form, of the History row, the cardio detail and the Progreso Cardio block, and of the cardio routine editor, the cardio picker and the Registrar cardio entry in Entreno are reviewed against the design gates
- **Then** each meets the gates at 390 and 1280 px in light and dark with empty, running, paused, saved, error and conflict states where they apply and Spanish copy at final length, and the manifest of docs/design/concepts/07 records the acceptance of the product owner
- **Verification:** Web: Automated

#### NAV-049 · The overhaul concepts are accepted
- **Delta:** modified
- **Requirement:** NAV-R04
- **Type:** Success
- **Given** the concept files of docs/design/concepts/nature-overhaul for the error pages, Hoy, Progreso and Asistente, built from the mockups the product owner accepted on 2026-12-12
- **When** the design gates test reads them and the reviewer checks each against the gates
- **Then** each meets the gates, records its acceptance in its manifest, draws the states listed in its mockup, and DESIGN.md generatedConcepts lists it with its own line
- **Verification:** Web: Automated
