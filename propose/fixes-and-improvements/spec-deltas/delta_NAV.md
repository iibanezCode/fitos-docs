# NAV — Shell and Hoy

## NAV

### NAV-R01 · Authenticated shell
- **Delta:** modified
- **Statement:** The shell MUST show a sidebar from 1024 px, an icon rail from 768 to 1023 px and a bottom bar below 768 px, with Hoy, Entreno, Progreso and Nutrición and nothing else, the fourth tab defined in NUT-R06. The top bar MUST show, at every size, one Comunidad button beside the Asistente button that opens /app/comunidad, the notifications bell with a single unread count that opens /app/notificaciones, and the profile control that opens Ajustes, each at least 44 px to touch with an accessible name; Comunidad MUST NOT be a tab and MUST NOT appear a second time in the sidebar, the icon rail, the bottom bar or Hoy, and the profile MUST NOT appear a second time in the sidebar or the icon rail.

### NAV-R07 · Secondary screens link back
- **Delta:** new
- **Statement:** Every screen that has a parent screen MUST show at the start of its header a link «‹ <parent>» to a fixed parent route, at least 44 px to touch and named «Volver a <parent>»: the screens under Nutrición (Añadir alimento, Comidas, Objetivo, Recetas, Nueva receta, Receta, Editar receta) to /app/nutricion; the screens under Entreno (Cardio, Ejercicios, Ejercicio, Rutinas archivadas, Nueva rutina, Rutina, Editar rutina, Sesión) to /app/entreno or, for Ejercicio, Editar rutina and Sesión, to the list they come from; the four screens of Ajustes to /app/ajustes; and Asistente, Comunidad and Notificaciones to /app/hoy. The tab roots and the full-screen loggers MUST NOT show it, and the link MUST NOT depend on the browser history.

### NAV-R08 · Shell controls are styled and reachable
- **Delta:** new
- **Statement:** Cerrar sesión MUST be a styled secondary button of at least 44 px at every width, and every button and link the member presses MUST be at least 44 px to touch (the Cuerpo and Entreno links of Progreso, the inline links of the screens and Editar in a routine included), with no inline link squeezed between two buttons.

### NAV-R09 · Spanish dates and counts
- **Delta:** new
- **Statement:** Dates MUST read in Spanish with only their first letter in capitals («Viernes, 11 de diciembre de 2026», never «De») and counts MUST agree in number («1 ejercicio», «2 ejercicios»).

#### NAV-001 · Sidebar from 1024 px
- **Delta:** modified
- **Requirement:** NAV-R01
- **Type:** Success
- **Given** a signed-in member on a 1280 px screen
- **When** the member opens the app
- **Then** the sidebar shows Hoy, Entreno, Progreso and Nutrición and nothing else, and the profile in the top bar opens Ajustes
- **Verification:** Web: Manual

#### NAV-020 · The top bar fits at every width
- **Delta:** modified
- **Requirement:** NAV-R01
- **Type:** Success
- **Priority:** High
- **Given** a member at 390, 768 and 1280 px in light and dark
- **When** the member sees the top bar with Asistente, Comunidad, the bell and the profile
- **Then** all four controls are in the top bar at the three widths, each is visible, at least 44 px to touch, legible with an icon or avatar of at least 24 px and not overlapping, there is no horizontal scroll, and where labels do not fit the icon keeps an accessible name
- **Verification:** Web: Manual

#### NAV-031 · The profile lives in the top bar only
- **Delta:** new
- **Requirement:** NAV-R01
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member at 390, 768 and 1280 px
- **When** the member opens the app and presses the profile control
- **Then** the top bar has one profile link named «Perfil y ajustes» to /app/ajustes, the sidebar and the icon rail have no profile entry and the four tabs are unchanged
- **Verification:** Web: Automated

#### NAV-032 · Nutrición screens link back to Nutrición
- **Delta:** new
- **Requirement:** NAV-R07
- **Type:** Success
- **Priority:** High
- **Given** a member on Añadir alimento, Comidas, Objetivo, Recetas, Nueva receta, a recipe and its editor opened by direct link
- **When** the member presses the back link of each screen
- **Then** each shows «‹ Nutrición» named «Volver a Nutrición» and the link opens /app/nutricion without using the browser history
- **Verification:** Web: Automated

#### NAV-033 · Entreno screens link back to their list
- **Delta:** new
- **Requirement:** NAV-R07
- **Type:** Success
- **Given** a member on Cardio, Ejercicios, an exercise, Rutinas archivadas, Nueva rutina, a routine, its editor and a finished session
- **When** the member presses the back link of each screen
- **Then** each shows «‹ Entreno» named «Volver a Entreno» and opens /app/entreno, except an exercise, which goes back to Ejercicios, an editor, which goes back to its routine, and a session, which goes back to the Sesiones segment of Entreno
- **Verification:** Web: Automated

#### NAV-034 · Ajustes and the top bar screens link back
- **Delta:** new
- **Requirement:** NAV-R07
- **Type:** Success
- **Given** a member on Perfil, Preferencias, Seguridad, Datos, Asistente, Comunidad and Notificaciones
- **When** the member presses the back link of each screen
- **Then** the four Ajustes screens link to Ajustes, the other three link to Hoy, the tab roots show no back link and the loggers keep their own exit
- **Verification:** Web: Automated

#### NAV-035 · Cerrar sesión is a styled button
- **Delta:** new
- **Requirement:** NAV-R08
- **Type:** Success
- **Given** a signed-in member on Hoy, Entreno and Ajustes at 390, 768 and 1280 px in light and dark
- **When** the member looks for Cerrar sesión and presses it
- **Then** it is a secondary styled button of at least 44 px high with the shell typography, it is reachable without overlapping other controls, and pressing it ends the session
- **Verification:** Web: Manual

#### NAV-036 · Touch targets reach 44 px
- **Delta:** new
- **Requirement:** NAV-R08
- **Type:** Success
- **Given** a member on Progreso, the routine list and detail, the concept screens and Ajustes at 390 px and at 200% zoom
- **When** the member measures the links and buttons of those screens
- **Then** the Cuerpo and Entreno links, the inline links and Editar measure at least 44 px in height and width, and Editar is a button in the action row, not an underlined link between buttons
- **Verification:** Web: Manual

#### NAV-037 · The date of Hoy reads in Spanish
- **Delta:** new
- **Requirement:** NAV-R09
- **Type:** Success
- **Given** a member opening Hoy on Friday 11 December 2026
- **When** Hoy renders its header
- **Then** the date reads «Viernes, 11 de diciembre de 2026», with the particles «de» in lower case
- **Verification:** Web: Automated

#### NAV-038 · Counts agree in number
- **Delta:** new
- **Requirement:** NAV-R09
- **Type:** Success
- **Given** a session of one exercise, a session of two and a routine of one exercise
- **When** Hoy, History, the finish summary and the routine saved message show them
- **Then** they read «1 ejercicio» and «2 ejercicios», and no screen shows «1 ejercicios»
- **Verification:** Web: Automated

#### NAV-010 · Every new screen has an accepted concept
- **Delta:** modified
- **Requirement:** NAV-R04
- **Type:** Success
- **Given** the screens built by every propose, each with its concept file under docs/design/concepts
- **When** the concepts are reviewed against the design gates
- **Then** each concept meets the gates and DESIGN.md generatedConcepts lists it with its own line per file, with folder, file, screen, widths and acceptance date, and a folder line alone is not enough
- **Verification:** Web: Manual

#### NAV-039 · The manifest of the 07 concepts is consistent
- **Delta:** new
- **Requirement:** NAV-R04
- **Type:** Success
- **Given** the manifest of docs/design/concepts/07
- **When** the design gates test reads it
- **Then** every deviation reads as one clear sentence about DESIGN.md generatedConcepts and none contradicts itself, in the same form as the manifests of 04-03, 05, 08ab and 14
- **Verification:** Web: Automated
