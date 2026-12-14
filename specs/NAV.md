# NAV — Shell and Hoy

## 4. Functional requirements


### NAV-R01 · Authenticated shell
- **Statement:** The shell MUST show a sidebar from 1024 px, an icon rail from 768 to 1023 px and a bottom bar below 768 px, with Hoy, Entreno, Progreso and Nutrición and nothing else, the fourth tab defined in NUT-R06; the bottom bar MUST float above the content inside the safe area on its own layer, and the active destination MUST read as carved in every navigation. The top bar MUST show, at every size, one Comunidad button beside the Asistente button that opens /app/comunidad, the notifications bell with a single unread count that opens /app/notificaciones, and the profile control that opens Ajustes, each at least 44 px to touch with an accessible name, and MUST NOT repeat the title of the screen; Comunidad MUST NOT be a tab and MUST NOT appear a second time in the sidebar, the icon rail, the bottom bar or Hoy, and the profile MUST NOT appear a second time in the sidebar or the icon rail.
- **Evidence** (internal): fitos-web@e9bf109e474889ec6a21e1a3275e04c85cdf6d99 app/shell/destinations.ts:3 · destinations

#### NAV-001 · Sidebar from 1024 px
- **Type:** Success
- **Given** a signed-in member on a 1280 px screen
- **When** the member opens the app
- **Then** the sidebar shows Hoy, Entreno, Progreso and Nutrición and nothing else, and the profile in the top bar opens Ajustes
- **Verification:** Web: Manual

#### NAV-002 · Icon rail from 768 to 1023 px
- **Type:** Success
- **Given** a signed-in member on a 768 px screen
- **When** the member opens the app
- **Then** an icon rail shows the four tabs
- **Verification:** Web: Manual

#### NAV-003 · Bottom bar below 768 px
- **Type:** Success
- **Given** a signed-in member on a 390 px screen
- **When** the member opens the app
- **Then** a bottom bar shows the four tabs
- **Verification:** Web: Manual


#### NAV-018 · The top bar opens Comunidad and the bell
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member at 390, 768 and 1280 px
- **When** the member opens the app and presses Comunidad and then the bell
- **Then** the top bar shows one Comunidad link to /app/comunidad beside Asistente and one bell to /app/notificaciones with its count, the title is «Comunidad», there is no second Comunidad entry in the sidebar, rail, bottom bar or Hoy, and the four tabs are unchanged
- **Verification:** Web: Automated


#### NAV-019 · Hoy carries no social card
- **Type:** Success
- **Given** a member with friends and a pending request
- **When** the member opens Hoy
- **Then** Hoy shows no friend, request or profile card and no link to /app/comunidad, and its tiles are unchanged
- **Verification:** Web: Automated


#### NAV-020 · The top bar fits at every width
- **Type:** Success
- **Priority:** High
- **Given** a member at 390, 768 and 1280 px in light and dark
- **When** the member sees the top bar with Asistente, Comunidad, the bell and the profile
- **Then** all four controls are in the top bar at the three widths, each is visible, at least 44 px to touch, legible with an icon or avatar of at least 24 px and not overlapping, there is no horizontal scroll, and where labels do not fit the icon keeps an accessible name
- **Verification:** Web: Manual


#### NAV-031 · The profile lives in the top bar only
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member at 390, 768 and 1280 px
- **When** the member opens the app and presses the profile control
- **Then** the top bar has one profile link named «Perfil y ajustes» to /app/ajustes, the sidebar and the icon rail have no profile entry and the four tabs are unchanged
- **Verification:** Web: Automated


#### NAV-047 · The bottom bar floats inside the safe area
- **Type:** Success
- **Given** a member below 768 px
- **When** the shell renders and the member scrolls to the end of a long screen
- **Then** the bottom bar floats on its own layer with the safe-area inset, the active tab is carved, and the last content stays reachable above it
- **Verification:** Web: Automated · Web: Manual


#### NAV-048 · Each screen shows its title once
- **Type:** Success
- **Given** Hoy, Entreno, Nutrición, Progreso, Asistente, Comunidad and Ajustes
- **When** each renders in the shell
- **Then** each has one h1, the top bar shows no section title, and Hoy does not repeat «Hoy» as a heading of its cards
- **Verification:** Web: Automated

### NAV-R02 · Tab state
- **Statement:** Each tab MUST keep its own stack and scroll, in-tab state MUST be addressable by URL, and the logger MUST hide the bottom bar while a draft is open; moving between screens MUST keep the shell mounted while the session is checked again in the background, and only a 401 MUST leave the screen, to log in with the screen as next.
- **Evidence** (internal): fitos-web@e9bf109e474889ec6a21e1a3275e04c85cdf6d99 app/shell/tab-memory.ts:5 · remember

#### NAV-004 · Each tab keeps its stack and scroll
- **Type:** Success
- **Given** a member who scrolled one tab and opened a detail in another
- **When** the member switches between tabs
- **Then** each tab returns to its own place
- **Verification:** Web: Manual


#### NAV-005 · The segment is addressable by URL
- **Type:** Success
- **Given** a member on Entreno
- **When** the member opens ?segmento=sesiones and reloads
- **Then** Sesiones is shown both times
- **Verification:** Web: Automated


#### NAV-006 · The logger hides the bottom bar and the detail keeps it
- **Type:** Success
- **Given** a member with a draft on a 390 px screen
- **When** the member opens the logger and then a finished session
- **Then** the logger hides the bottom bar and the finished session detail shows it
- **Verification:** Web: Manual


#### NAV-046 · Moving between screens keeps the shell
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member on Hoy, and the same member whose session expires before the next move
- **When** the member goes to Entreno and then to Progreso with a segment in the URL
- **Then** the shell, its top bar and its navigation stay mounted, «Comprobando tu sesión…» never replaces them, the session is checked again on each move, and after the expiry the move ends on log in with the screen as next
- **Verification:** Web: Automated

### NAV-R03 · Hoy
- **Statement:** Hoy MUST show the header, the Entreno, Nutrición and Progreso cards and today's timeline. The Entreno card MUST show this week's sessions against the target as a ring with the weekly volume and carry the training streak as a badge of completed weeks that opens its detail with the current streak, the best streak, this week's progress against the target and the rule in plain language. The Nutrición card MUST show today's kcal against the daily target with the remaining kcal and protein, carbohydrate and fat meters, the totals without meters and a quiet link to set a target when there is no target, and a short line with Añadir comida when nothing is logged today. The Progreso card MUST show the latest weight with its 14-day change and the trend as a sparkline, or «Sin tendencia todavía» with fewer than three measurements in those days, «Sin mediciones» without any measurement, and with a weight goal «Faltan N kg» with a meter or «Meta alcanzada». The empty state with the shortcut Crear tu primera rutina MUST appear only while the member has no completed sessions. Hoy MUST NOT show a next-session card.
- **Evidence** (internal): fitos-web@e9bf109e474889ec6a21e1a3275e04c85cdf6d99 app/hoy/Hoy.tsx:17 · Hoy

#### NAV-007 · Hoy shows the empty state before any session
- **Type:** Success
- **Given** a member with no completed sessions
- **When** the member opens Hoy
- **Then** the empty state shows the shortcut Crear tu primera rutina
- **Verification:** Web: Manual


#### NAV-008 · Hoy says there are no sessions today
- **Type:** Success
- **Given** a member with completed sessions but none today
- **When** the member opens Hoy
- **Then** the timeline shows a short «sin sesiones hoy» line and not the empty state
- **Verification:** Web: Manual


#### NAV-009 · Hoy lists today's completed sessions
- **Type:** Success
- **Given** a member who finished a session today
- **When** the member opens Hoy
- **Then** the timeline lists that session and the tiles show the weekly figures
- **Verification:** Web: Automated


#### NAV-012 · Hoy shows the streak badge and its detail
- **Type:** Success
- **Priority:** High
- **Given** a member with a streak of 4 weeks, a target of 3 and 2 sessions this week
- **When** the member opens Hoy and taps the badge
- **Then** the Entreno tile shows «4 semanas» without flame or countdown, and the detail shows the current streak, the best streak, «2 de 3» for this week and the rule
- **Verification:** Web: Automated


#### NAV-013 · Hoy shows no badge without a streak
- **Type:** Success
- **Given** a member whose current streak is 0
- **When** the member opens Hoy
- **Then** the Entreno tile shows no streak badge and the weekly figures stay
- **Verification:** Web: Automated


#### NAV-014 · Hoy shows the latest weight and its change
- **Type:** Success
- **Given** a member with measurements today and in the last 14 days, and a member with one measurement
- **When** each opens Hoy
- **Then** the first sees the latest weight, the 14-day change, the trend as a sparkline and the waist only if recorded, and the second sees the latest weight with «Sin tendencia todavía» and no sparkline
- **Verification:** Web: Automated

#### NAV-015 · Hoy without measurements says so
- **Type:** Success
- **Given** a member with no measurements
- **When** the member opens Hoy
- **Then** the Progreso tile shows «Sin mediciones»
- **Verification:** Web: Automated


#### NAV-040 · Hoy shows the week against the target as a ring
- **Type:** Success
- **Given** a member with a target of 3, 4 sessions this week and 30589 kg of volume, and a member with no sessions this week
- **When** each opens Hoy
- **Then** the first sees a full ring read as «4 de 3 sesiones» with «30.589 kg» of volume, and the second an empty ring read as «0 de 3 sesiones»
- **Verification:** Web: Automated


#### NAV-041 · Hoy shows today's kcal and macros against the target
- **Type:** Success
- **Priority:** High
- **Given** a member with a target of 2180 kcal, 140 g protein, 240 g carbohydrates and 70 g fat, and 1480 kcal, 96 g, 148 g and 34 g logged today
- **When** the member opens Hoy
- **Then** the Nutrición card shows 1.480 of 2.180 kcal as a ring, «700 kcal restantes» and three meters with 96 / 140 g, 148 / 240 g and 34 / 70 g, and links to Nutrición
- **Verification:** Web: Automated


#### NAV-042 · Without a target Hoy shows the totals
- **Type:** Success
- **Given** a member without a daily target and 1480 kcal logged today
- **When** the member opens Hoy
- **Then** the Nutrición card shows «1.480 kcal hoy» and the grams of each macro without ring or meters, and a quiet link to set a target
- **Verification:** Web: Automated


#### NAV-043 · Without entries Hoy offers Añadir comida
- **Type:** Success
- **Given** a member with a target and nothing logged today, and a member whose day fails to load
- **When** each opens Hoy
- **Then** the first sees an empty ring, «Aún no has registrado comidas hoy» and Añadir comida, and the second sees the card's error with a retry while the other cards stay
- **Verification:** Web: Automated


#### NAV-044 · Hoy shows what remains to the weight goal
- **Type:** Success
- **Given** a member with a goal of 77.0 kg, 2.3 kg remaining and progress 0.5, a member who reached the goal and a member who shows weights in lb
- **When** each opens Hoy
- **Then** the first sees «Meta 77,0 kg», «Faltan 2,3 kg» and a half-full meter, the second «Meta alcanzada» with a full meter, the third the same figures in lb, and a member without a goal sees neither
- **Verification:** Web: Automated


#### NAV-045 · Hoy shows no next-session card
- **Type:** Success
- **Given** a member with active routines
- **When** the member opens Hoy
- **Then** no card proposes a next session or an estimated duration, and the only actions are the card links, the streak badge and the empty-state shortcut
- **Verification:** Web: Automated

### NAV-R04 · Design gates
- **Statement:** Each new or redesigned screen MUST have an accepted concept at 390 and 1280 px in light and dark, using semantic tokens, showing empty, loading, error and saved states, with Spanish copy at final length and any deviation from DESIGN.md recorded; the concepts of the visual overhaul MUST live in docs/design/concepts/nature-overhaul.
- **Evidence** (internal): fitos-web@e9bf109e474889ec6a21e1a3275e04c85cdf6d99 docs/design/concepts/01/manifest.json:1

#### NAV-010 · Every new screen has an accepted concept
- **Type:** Success
- **Given** every screen with a concept file under docs/design/concepts, each with its own concept file
- **When** the concepts are reviewed against the design gates
- **Then** each concept meets the gates and DESIGN.md generatedConcepts lists it with its own line per file, with folder, file, screen, widths and acceptance date, and a folder line alone is not enough
- **Verification:** Web: Manual

#### NAV-016 · The new Progreso screens have accepted concepts
- **Type:** Success
- **Given** the Cuerpo screen and the Entreno segment of Progreso, each with its concept file
- **When** the concepts of Cuerpo and of the Entreno segment of Progreso are reviewed against the design gates
- **Then** each meets the gates, the week summary, the target sheet and the Hoy changes are drawn inside them and both are listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual

#### NAV-017 · The accepted concepts are recorded as accepted
- **Type:** Success
- **Given** the manifest of the concepts of propose 08ab, which the product owner accepted on 2026-12-10
- **When** the design gates test reads it
- **Then** each concept records its acceptance by the product owner on that date and none says that its acceptance is pending
- **Verification:** Web: Automated


#### NAV-039 · The manifest of the 07 concepts is consistent
- **Type:** Success
- **Given** the manifest of docs/design/concepts/07
- **When** the design gates test reads it
- **Then** every deviation reads as one clear sentence about DESIGN.md generatedConcepts and none contradicts itself, in the same form as the manifests of 04-03, 05, 08ab and 14
- **Verification:** Web: Automated


#### NAV-049 · The overhaul concepts are accepted
- **Type:** Success
- **Given** the concept files of docs/design/concepts/nature-overhaul for the error pages, Hoy, Progreso and Asistente, built from the mockups the product owner accepted on 2026-12-12
- **When** the design gates test reads them and the reviewer checks each against the gates
- **Then** each meets the gates, records its acceptance in its manifest, draws the states listed in its mockup, and DESIGN.md generatedConcepts lists it with its own line
- **Verification:** Web: Automated · Web: Manual

### NAV-R05 · Color scheme
- **Statement:** The web MUST use the light theme by default and the dark theme only when it is chosen, with no automatic mode that follows the system. The last choice on a browser MUST be kept in a cookie and applied by a script before the first paint on every screen, the public ones included, so that no other theme is painted first; a signed-in member's saved choice (ACC-R03) MUST take precedence and update the cookie.
- **Evidence** (internal):
  - fitos-web@e4c3fbc16a2465f7a429beda06e92cc35de7cb1c app/design/tokens.css:37 · data-theme
  - fitos-web@e4c3fbc16a2465f7a429beda06e92cc35de7cb1c app/design/theme.ts:21 · themeScript
  - fitos-web@e4c3fbc16a2465f7a429beda06e92cc35de7cb1c app/account/ProfileProvider.tsx:11 · theme

#### NAV-011 · Public screens use the last chosen theme
- **Type:** Success
- **Given** a visitor whose browser has no theme cookie and one whose cookie holds dark, both with the system set to dark
- **When** each opens login and registro
- **Then** the first sees the light theme and the second the dark theme, whatever the system prefers
- **Verification:** Web: Automated · Web: Manual


#### NAV-050 · The chosen theme is painted first
- **Type:** Success
- **Priority:** High
- **Given** a member whose saved theme is dark on a browser with the system set to light and no cookie, and the same member after choosing light in Preferencias
- **When** the member opens Hoy, reloads and logs out
- **Then** the first load applies dark as soon as the profile arrives and stores it in the cookie, every later paint, login included, starts in the stored theme before hydration without showing the other, and after choosing light the cookie and the next paint are light
- **Verification:** Web: Automated · Web: Manual

### NAV-R06 · Entreno entry points
- **Statement:** Entreno MUST offer Entreno libre and Registrar cardio as secondary actions of the hero when there is no draft and in the empty state next to Crear rutina, MUST show only Continuar sesión in the hero while a draft exists, whichever kind it is, and MUST link the exercise library from Rutinas; the library MUST NOT be a segment, a bottom-bar destination or a top-bar item.
- **Evidence** (internal):
  - fitos-web@a0facb831d0d79e49f5c59a6f78fec6413ee4ede app/sessions/EntrenoHero.tsx:12 · EntrenoHero
  - fitos-web@a0facb831d0d79e49f5c59a6f78fec6413ee4ede app/sessions/StartFree.tsx:9 · StartFree

#### NAV-021 · The hero starts a free session
- **Type:** Success
- **Priority:** High
- **Given** a member with routines and no draft
- **When** the member opens Entreno and taps Entreno libre
- **Then** the hero shows Empezar for the most recent routine as the primary action and Entreno libre and Registrar cardio as the secondary ones, the tap on Entreno libre starts a draft without a routine and opens the logger
- **Verification:** Web: Automated

#### NAV-022 · With a draft the hero offers only to continue
- **Type:** Success
- **Given** a member with a draft, free or from a routine
- **When** the member opens Entreno
- **Then** the hero shows Sesión en curso with Continuar sesión and no Entreno libre
- **Verification:** Web: Automated


#### NAV-023 · The empty state offers a free session
- **Type:** Success
- **Priority:** High
- **Given** a member without routines and without a draft
- **When** the member opens Entreno
- **Then** the empty state offers Crear rutina, Entreno libre and Registrar cardio and the second starts a free session
- **Verification:** Web: Automated

#### NAV-024 · Rutinas links to the library and it is not a destination
- **Type:** Success
- **Given** a member in Entreno on a 390 px screen
- **When** the member opens Rutinas and follows Biblioteca de ejercicios
- **Then** the library opens at its own route inside Entreno, Rutinas and Sesiones stay the only segments and the bottom bar keeps its four tabs
- **Verification:** Web: Automated


#### NAV-025 · The exercise and free session screens have accepted concepts
- **Type:** Success
- **Priority:** High
- **Given** the exercise creation sheet, the library and the detail, and the free session screens, each with its concept file
- **When** the concepts of the creation sheet in the picker, the library and the detail, and of the Entreno libre hero, the empty logger and the finish summary with Guardar como rutina are reviewed against the design gates
- **Then** each meets the gates at 390 and 1280 px in light and dark with empty, loading, error and saved states and Spanish copy at final length, and all are listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual

#### NAV-026 · The hero opens the cardio logger
- **Type:** Success
- **Priority:** High
- **Given** a member with routines and no draft
- **When** the member opens Entreno and taps Registrar cardio
- **Then** the cardio logger opens at its own route inside Entreno with the bottom bar hidden only once a draft exists
- **Verification:** Web: Automated

#### NAV-027 · With a cardio draft the hero offers only to continue
- **Type:** Success
- **Given** a member with a cardio draft
- **When** the member opens Entreno
- **Then** the hero shows Sesión de cardio en curso with Continuar sesión, which opens the cardio logger, and neither Entreno libre nor Registrar cardio
- **Verification:** Web: Automated


#### NAV-028 · The empty state offers cardio
- **Type:** Success
- **Given** a member without routines and without a draft
- **When** the member opens Entreno and taps Registrar cardio
- **Then** the cardio logger opens and the empty state keeps Crear rutina and Entreno libre
- **Verification:** Web: Automated


#### NAV-029 · Hoy lists a cardio session
- **Type:** Success
- **Priority:** High
- **Given** a member with a strength session and the cardio session Cardio 11 dic of 32 minutes and 5,00 km today
- **When** the member opens Hoy
- **Then** the timeline lists both as sessions of the day, the cardio one with its name, «Cardio», «32 min» and «5,00 km», and the empty-state shortcut is not shown
- **Verification:** Web: Automated


#### NAV-030 · The cardio screens have accepted concepts
- **Type:** Success
- **Priority:** High
- **Given** the cardio screens, each with its concept file
- **When** the concepts of the cardio logger with its stopwatch states and the manual form, of the History row, the cardio detail and the Progreso Cardio block, and of the cardio routine editor, the cardio picker and the Registrar cardio entry in Entreno are reviewed against the design gates
- **Then** each meets the gates at 390 and 1280 px in light and dark with empty, running, paused, saved, error and conflict states where they apply and Spanish copy at final length, and the manifest of docs/design/concepts/07 records the acceptance of the product owner
- **Verification:** Web: Manual

### NAV-R07 · Secondary screens link back
- **Statement:** Every screen that has a parent screen MUST show at the start of its header a link «‹ <parent>» to a fixed parent route, at least 44 px to touch and named «Volver a <parent>»: the screens under Nutrición (Añadir alimento, Comidas, Objetivo, Recetas, Nueva receta, Receta, Editar receta) to /app/nutricion; the screens under Entreno (Cardio, Ejercicios, Ejercicio, Rutinas archivadas, Nueva rutina, Rutina, Editar rutina, Sesión) to /app/entreno or, for Ejercicio, Editar rutina and Sesión, to the list they come from; the four screens of Ajustes to /app/ajustes; and Asistente, Comunidad and Notificaciones to /app/hoy. The tab roots and the full-screen loggers MUST NOT show it, and the link MUST NOT depend on the browser history.
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/shell/TopBar.tsx:6 · TopBar
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/shell/destinations.ts:22 · backForPath



#### NAV-032 · Nutrición screens link back to Nutrición
- **Type:** Success
- **Priority:** High
- **Given** a member on Añadir alimento, Comidas, Objetivo, Recetas, Nueva receta, a recipe and its editor opened by direct link
- **When** the member presses the back link of each screen
- **Then** each shows «‹ Nutrición» named «Volver a Nutrición» and the link opens /app/nutricion without using the browser history
- **Verification:** Web: Automated


#### NAV-033 · Entreno screens link back to their list
- **Type:** Success
- **Given** a member on Cardio, Ejercicios, an exercise, Rutinas archivadas, Nueva rutina, a routine, its editor and a finished session
- **When** the member presses the back link of each screen
- **Then** each shows «‹ Entreno» named «Volver a Entreno» and opens /app/entreno, except an exercise, which goes back to Ejercicios, an editor, which goes back to its routine, and a session, which goes back to the Sesiones segment of Entreno
- **Verification:** Web: Automated


#### NAV-034 · Ajustes and the top bar screens link back
- **Type:** Success
- **Given** a member on Perfil, Preferencias, Seguridad, Datos, Asistente, Comunidad and Notificaciones
- **When** the member presses the back link of each screen
- **Then** the four Ajustes screens link to Ajustes, the other three link to Hoy, the tab roots show no back link and the loggers keep their own exit
- **Verification:** Web: Automated

### NAV-R08 · Shell controls are styled and reachable
- **Statement:** Cerrar sesión MUST be a styled secondary button of at least 44 px at the end of Ajustes and nowhere else, and every button and link the member presses MUST be at least 44 px to touch (the Cuerpo and Entreno links of Progreso, the inline links of the screens and Editar in a routine included), with no inline link squeezed between two buttons.
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/shell/Shell.tsx:17 · Shell
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/shell/shell.css:47 · logout-button

#### NAV-035 · Cerrar sesión lives at the end of Ajustes
- **Type:** Success
- **Given** a signed-in member on Hoy, Entreno and Ajustes at 390, 768 and 1280 px in light and dark
- **When** the member looks for Cerrar sesión and presses it
- **Then** it appears only at the end of Ajustes, as a secondary styled button of at least 44 px with the shell typography, Hoy and Entreno no longer show it at their foot, and pressing it ends the session
- **Verification:** Web: Automated · Web: Manual

#### NAV-036 · Touch targets reach 44 px
- **Type:** Success
- **Given** a member on Progreso, the routine list and detail, the concept screens and Ajustes at 390 px and at 200% zoom
- **When** the member measures the links and buttons of those screens
- **Then** the Cuerpo and Entreno links, the inline links and Editar measure at least 44 px in height and width, and Editar is a button in the action row, not an underlined link between buttons
- **Verification:** Web: Manual

### NAV-R09 · Spanish dates and counts
- **Statement:** Dates MUST read in Spanish with only their first letter in capitals («Viernes, 11 de diciembre de 2026», never «De») and counts MUST agree in number («1 ejercicio», «2 ejercicios»).
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/progress/format.ts:7 · formatToday
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/shared/plural.ts:2 · exerciseCount


#### NAV-037 · The date of Hoy reads in Spanish
- **Type:** Success
- **Given** a member opening Hoy on Friday 11 December 2026
- **When** Hoy renders its header
- **Then** the date reads «Viernes, 11 de diciembre de 2026», with the particles «de» in lower case
- **Verification:** Web: Automated


#### NAV-038 · Counts agree in number
- **Type:** Success
- **Given** a session of one exercise, a session of two and a routine of one exercise
- **When** Hoy, History, the finish summary and the routine saved message show them
- **Then** they read «1 ejercicio» and «2 ejercicios», and no screen shows «1 ejercicios»
- **Verification:** Web: Automated

## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.1.0 | v0.1.0 | Delivery | NAV-001, NAV-002, NAV-003, NAV-004, NAV-005, NAV-006, NAV-007, NAV-008, NAV-009, NAV-010, NAV-R01, NAV-R02, NAV-R03, NAV-R04 |
| v0.3.1 | v0.3.1 | Delivery | NAV-001, NAV-002, NAV-003, NAV-R01 |
| v0.4.1 | v0.4.1 | Delivery | NAV-011, NAV-R05 |
| v0.7.0 | v0.7.0 | Delivery | NAV-012, NAV-013, NAV-014, NAV-015, NAV-016, NAV-R03 |
| v0.7.1 | v0.7.1 | Delivery | NAV-017 |
| v0.8.0 | v0.8.0 | Delivery | NAV-018, NAV-019, NAV-020, NAV-021, NAV-022, NAV-023, NAV-024, NAV-025, NAV-R01, NAV-R06 |
| v0.9.0 | v0.9.0 | Delivery | NAV-021, NAV-023, NAV-026, NAV-027, NAV-028, NAV-029, NAV-030, NAV-R06 |
| v0.9.1 | v0.9.1 | Delivery | NAV-001, NAV-010, NAV-020, NAV-031, NAV-032, NAV-033, NAV-034, NAV-035, NAV-036, NAV-037, NAV-038, NAV-039, NAV-R01, NAV-R07, NAV-R08, NAV-R09 |
| v0.9.2 | v0.9.2 | Delivery | NAV-010, NAV-016, NAV-025, NAV-026, NAV-030 |
| v0.10.0 | v0.10.0 | Delivery | NAV-011, NAV-014, NAV-035, NAV-040, NAV-041, NAV-042, NAV-043, NAV-044, NAV-045, NAV-046, NAV-047, NAV-048, NAV-049, NAV-050, NAV-R01, NAV-R02, NAV-R03, NAV-R04, NAV-R05, NAV-R08 |
