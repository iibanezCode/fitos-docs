# NAV — Shell and Hoy

## 4. Functional requirements


### NAV-R01 · Authenticated shell
- **Statement:** The shell MUST show a sidebar from 1024 px, an icon rail from 768 to 1023 px and a bottom bar below 768 px, with Hoy, Entreno, Progreso and Nutrición, the fourth tab defined in NUT-R06, and Ajustes opened from the profile. The top bar MUST show, at every size, one Comunidad button beside the Asistente button that opens /app/comunidad and the notifications bell with a single unread count that opens /app/notificaciones; Comunidad MUST NOT be a tab and MUST NOT appear a second time in the sidebar, the icon rail, the bottom bar or Hoy.
- **Evidence** (internal): fitos-web@e9bf109e474889ec6a21e1a3275e04c85cdf6d99 app/shell/destinations.ts:3 · destinations

#### NAV-001 · Sidebar from 1024 px
- **Type:** Success
- **Given** a signed-in member on a 1280 px screen
- **When** the member opens the app
- **Then** the sidebar shows Hoy, Entreno, Progreso and Nutrición and the profile opens Ajustes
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
- **Then** every control is visible, at least 44 px to touch, legible and not overlapping, with no horizontal scroll, and where labels do not fit the icon keeps an accessible name
- **Verification:** Web: Manual

### NAV-R02 · Tab state
- **Statement:** Each tab MUST keep its own stack and scroll, in-tab state MUST be addressable by URL, and the logger MUST hide the bottom bar while a draft is open.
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

### NAV-R03 · Hoy
- **Statement:** Hoy MUST show the header, the Entreno and Progreso tiles and today's timeline; the Entreno tile MUST carry the training streak as a badge of completed weeks that opens its detail with the current streak, the best streak, this week's progress against the target and the rule in plain language; the Progreso tile MUST show the latest weight with its 14-day change, or «Sin tendencia todavía» with fewer than three measurements in those days, and «Sin mediciones» without any measurement; the empty state with the shortcut Crear tu primera rutina MUST appear only while the member has no completed sessions.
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
- **Then** the first sees the latest weight, the 14-day change and the waist only if recorded, and the second sees the latest weight with «Sin tendencia todavía»
- **Verification:** Web: Automated


#### NAV-015 · Hoy without measurements says so
- **Type:** Success
- **Given** a member with no measurements
- **When** the member opens Hoy
- **Then** the Progreso tile shows «Sin mediciones»
- **Verification:** Web: Automated

### NAV-R04 · Design gates
- **Statement:** Each new screen MUST have an accepted concept at 390 and 1280 px in light and dark, using semantic tokens, showing empty, loading, error and saved states, with Spanish copy at final length and any deviation from DESIGN.md recorded.
- **Evidence** (internal): fitos-web@e9bf109e474889ec6a21e1a3275e04c85cdf6d99 docs/design/concepts/01/manifest.json:1


#### NAV-010 · Every new screen has an accepted concept
- **Type:** Success
- **Given** the screens built by this propose
- **When** the concepts are reviewed against the design gates
- **Then** each concept meets the gates and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual




#### NAV-016 · The new Progreso screens have accepted concepts
- **Type:** Success
- **Given** the screens built by this propose
- **When** the concepts of Cuerpo and of the Entreno segment of Progreso are reviewed against the design gates
- **Then** each meets the gates, the week summary, the target sheet and the Hoy changes are drawn inside them and both are listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual


#### NAV-017 · The accepted concepts are recorded as accepted
- **Type:** Success
- **Given** the manifest of the concepts of propose 08ab, which the product owner accepted on 2026-12-10
- **When** the design gates test reads it
- **Then** each concept records its acceptance by the product owner on that date and none says that its acceptance is pending
- **Verification:** Web: Automated

### NAV-R05 · Color scheme
- **Statement:** When no saved member theme is active, the web MUST follow the system color scheme, using dark semantic tokens when the system prefers dark and light tokens otherwise. A signed-in member's saved light or dark choice takes precedence as specified by ACC-R03.
- **Evidence** (internal):
  - fitos-web@fd31e13cfb3daf73e0c12253b8109a4e156a18b6 app/design/tokens.css:29 · prefers-color-scheme
  - fitos-web@fd31e13cfb3daf73e0c12253b8109a4e156a18b6 app/account/ProfileProvider.tsx:8 · theme


#### NAV-011 · Public screens follow the system scheme
- **Type:** Success
- **Given** a visitor without an active saved member theme
- **When** the visitor opens the public web with the system set to dark and then to light
- **Then** the public screens use dark tokens when the system prefers dark and light tokens when it prefers light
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
- **Given** the screens built by this propose
- **When** the concepts of the creation sheet in the picker, the library and the detail, and of the Entreno libre hero, the empty logger and the finish summary with Guardar como rutina are reviewed against the design gates
- **Then** each meets the gates at 390 and 1280 px in light and dark with empty, loading, error and saved states and Spanish copy at final length, and all are listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual


#### NAV-026 · The hero opens the cardio logger
- **Type:** Success
- **Priority:** High
- **Given** a member with routines and no draft
- **When** the member opens Entreno and taps Registrar cardio
- **Then** the cardio logger opens at its own route inside Entreno with the bottom bar hidden only once a draft exists, and no draft is created by the tap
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
- **Given** the screens built by this propose
- **When** the concepts of the cardio logger with its stopwatch states and the manual form, of the History row, the cardio detail and the Progreso Cardio block, and of the cardio routine editor, the cardio picker and the Registrar cardio entry in Entreno are reviewed against the design gates
- **Then** each meets the gates at 390 and 1280 px in light and dark with empty, running, paused, saved, error and conflict states where they apply and Spanish copy at final length, and the manifest of docs/design/concepts/07 records the acceptance of the product owner
- **Verification:** Web: Manual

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
