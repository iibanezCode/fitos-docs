# DSN

## DSN

### DSN-R01 · Theme tokens and contrast
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** The web MUST define the 24 semantic color roles of DESIGN.md v3.0 in light (wood, without white surfaces) and dark (warm charcoal), with every text pair at least 4.5:1 and every control outline and graphic pair at least 3:1 as DESIGN.md lists them; both themes MUST define the same shadow, halo and scrim tokens in tokens.css, and scale.css MUST hold the theme-independent motion, type scale, control height, z-index, radius and icon tokens; feature CSS MUST use only defined tokens and MUST NOT contain hex, rgb or rgba colors.
- **Evidence** (internal): fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/design/tokens.css:8 · surface-sunken

### DSN-R02 · Typography
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** The web MUST load Fraunces and Figtree with next/font/google as --font-fraunces and --font-figtree, set headings and figures in Fraunces with tabular numbers and text and controls in Figtree, and MUST NOT load Geist or Newsreader; the concepts of propose 01 MUST use the same variables instead of loading their own fonts.
- **Evidence** (internal): fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/layout.tsx:7 · fraunces

### DSN-R03 · Motion
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** Every transition and animation of the web MUST use the motion tokens and MUST run only when the member does not prefer reduced motion.
- **Evidence** (internal): fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/design/base.css:80 · prefers-reduced-motion

### DSN-R04 · Shared component layer
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** Screens MUST build buttons, button links, icon buttons, cards, list rows, figures, meters, rings, fields, selects, text areas, number fields, dialogs, confirmations, sheets, segmented controls, tabs, badges, chips, callouts, empty and loading states, toasts, page headers, charts with their tables, macro lines, action bars, avatars, tooltips, spinners and timers only from app/ui, styled in ui.css with ui- classes; a consistency test MUST fail on a direct button, input, select, textarea or dialog element, or a button, field or dialog style, outside app/ui, except in listed files that each name the task that removes them, and the list MUST be empty at delivery.
- **Evidence** (internal): fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/ui/index.ts:3 · Button

### DSN-R05 · Component catalog
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** /app/design MUST show every app/ui component with each variant and state, in a light and a dark panel side by side, only to a signed-in member, without an entry in any navigation, with noindex and without member data.
- **Evidence** (internal): fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/app/design/page.tsx:7 · DesignPage

### DSN-R06 · Dialogs and sheets
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** Every dialog, confirmation and sheet MUST use the shared Dialog on a native dialog element opened with showModal, with an accessible name, Escape and the backdrop closing it unless an action is running, focus moved inside on opening and returned to the control that opened it, a bottom sheet below 768 px and a centered dialog from 768 px; confirmations MUST use ConfirmDialog and no screen MUST call window.confirm.
- **Evidence** (internal): fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/ui/Dialog.tsx:63 · showModal

### DSN-R07 · Charts
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** Charts MUST be own SVG components from app/ui that put the current figure first and draw the chart in a carved well that fills its frame at every width, with at most four series, direct labels, a text summary and «Ver datos»; a point MUST show its value and date on hover, on touch and with the arrow keys, Escape MUST hide it, and the entry animation MUST run only without reduced motion. There MUST be no range selector, projection or prediction band.
- **Evidence** (internal): fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/ui/Charts.tsx:193 · LineChart

### DSN-R08 · Identity and metadata
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** The web MUST show the logo lockup in the sidebar and the compact mark in the mobile top bar and on the public screens, serve app/icon.svg with a light Fraunces F on a rounded sage square and its dark variant, serve an apple touch icon from the approved app icon, declare a theme color for light and for dark, viewport-fit cover and the color scheme, and MUST NOT serve a web manifest.
- **Evidence** (internal): fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/layout.tsx:14 · viewport

### DSN-R09 · Error and loading pages
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** An unknown route MUST answer 404 with a Spanish not-found page, inside the shell under /app; a screen that fails MUST show an error with Reintentar and Ir a Hoy while the shell stays; a failure of the root layout MUST show a page with the logo and Recargar; a route that loads MUST show a carved skeleton with a hidden «Cargando…» status; none MUST show a stack trace or an internal code.
- **Evidence** (internal): fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/not-found.tsx:5 · RootNotFound

### DSN-R10 · Visual pass
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** Every route MUST follow DESIGN.md v3.0 at 390 and 1280 px in light and dark: content carved, actions raised, the title once, colored text in action-text or attention-text, no text on surface-sunken, focus visible, no horizontal scroll and nothing clipped.
- **Evidence** (internal): fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/design/base.css:56 · focus-visible

#### DSN-020 · An unknown route shows the Spanish not-found page
- **Delta:** modified
- **Requirement:** DSN-R09
- **Type:** Failure
- **Given** a visitor on /no-existe and a signed-in member on /app/no-existe
- **When** each page renders
- **Then** both answer 404, the visitor sees «No encontramos esta página» with the logo and Ir a Hoy, and the member sees «Esta página no existe» inside the shell with Ir a Hoy
- **Verification:** Web: Automated

#### DSN-017 · The plot fills its frame at every width
- **Delta:** modified
- **Requirement:** DSN-R07
- **Type:** Success
- **Given** the Cuerpo and Entreno charts in the demo
- **When** the reviewer opens them at 390, 768 and 1280 px in light and dark
- **Then** each plot spans its well with the first and last dates at its ends, the axis labels keep their size, the ticks are round numbers and nothing is clipped
- **Verification:** Web: Automated

#### DSN-014 · Every sheet and dialog works at both widths
- **Delta:** modified
- **Requirement:** DSN-R06
- **Type:** Success
- **Given** each sheet and dialog of the web in the demo, with Bloquear, Reportar and the scanner opened where the environment allows
- **When** the reviewer opens and closes each at 390 and 1280 px in light and dark
- **Then** each is a bottom sheet at 390 and centered at 1280, with the scrim behind it, Escape and the backdrop closing it, focus returning to its opener and its actions raised
- **Verification:** Web: Automated

#### DSN-010 · The catalog shows every component
- **Delta:** modified
- **Requirement:** DSN-R05
- **Type:** Success
- **Given** the components exported by app/ui
- **When** the catalog page renders
- **Then** each exported component appears with its variants and its busy, disabled, empty and error states where it has them, once in a light panel and once in a dark panel
- **Verification:** Web: Automated

#### DSN-024 · The shell and Ajustes follow v3.0
- **Delta:** modified
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** a signed-in member in the demo
- **When** the reviewer opens Hoy, the four Ajustes screens, Notificaciones and the catalog at 390 and 1280 px in light and dark
- **Then** the sidebar, the floating bottom bar, the top bar and Ajustes follow DESIGN.md v3.0, the active tab is carved and the screens keep the statement of DSN-R10
- **Verification:** Web: Automated

#### DSN-025 · Hoy follows v3.0
- **Delta:** modified
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** the demo member and a new member without data
- **When** the reviewer opens Hoy and the streak detail at 390 and 1280 px in light and dark
- **Then** both match the accepted Hoy concept and keep the statement of DSN-R10
- **Verification:** Web: Automated

#### DSN-026 · Nutrición follows v3.0
- **Delta:** modified
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** the demo member
- **When** the reviewer opens Día, Añadir alimento with its modes and sources, Comidas, Objetivo, Recetas, a recipe, the recipe editor and every nutrition sheet at 390 and 1280 px in light and dark
- **Then** each keeps the statement of DSN-R10, Día's summary no longer shows content through it, Editar and Eliminar differ and invalid fields show the danger color
- **Verification:** Web: Automated

#### DSN-027 · Progreso follows v3.0
- **Delta:** modified
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** the demo member, a member without measurements and a member without a goal
- **When** the reviewer opens Cuerpo, the goal sheet, the measurement sheet and the Entreno segment at 390 and 1280 px in light and dark
- **Then** each matches the accepted Progreso concept and keeps the statement of DSN-R10
- **Verification:** Web: Automated

#### DSN-028 · Entreno follows v3.0
- **Delta:** modified
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** the demo member with routines, sessions, a strength draft and a cardio draft
- **When** the reviewer opens Entreno, Rutinas, a routine, the editor, Ejercicios, an exercise, the session logger, the cardio logger with its stopwatch, the manual cardio form, a session detail and the history at 390 and 1280 px in light and dark
- **Then** each keeps the statement of DSN-R10, the finish actions float above the content and the safe area, and Registrar cardio is a styled button link
- **Verification:** Web: Automated

#### DSN-029 · Asistente follows v3.0
- **Delta:** modified
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** the assistant on with the fake provider, a conversation with figures and sources, a pending proposal and a degraded reply
- **When** the reviewer opens Asistente at 390 and 1280 px in light and dark
- **Then** it matches the accepted Asistente concept, the proposal card is legible in dark and the screen keeps the statement of DSN-R10
- **Verification:** Web: Automated

#### DSN-030 · Comunidad follows v3.0
- **Delta:** modified
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** two demo members who follow each other, with a request, a notification and a public profile
- **When** the reviewer opens Comunidad, a profile, Solicitudes, Notificaciones and the Bloquear and Reportar sheets at 390 and 1280 px in light and dark
- **Then** each keeps the statement of DSN-R10 and the default button is the same as in the rest of the web
- **Verification:** Web: Automated

#### DSN-031 · Auth, onboarding and Cuenta follow v3.0
- **Delta:** modified
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** a visitor and a new member
- **When** the reviewer opens login, registro, check your email, password recovery, onboarding and the four Ajustes screens at 390 and 1280 px in light and dark
- **Then** the cards are carved, the fields carved with the border-strong outline, the primary action raised with its halo, the logo shown, and each keeps the statement of DSN-R10
- **Verification:** Web: Automated

#### DSN-032 · Every route follows v3.0
- **Delta:** modified
- **Requirement:** DSN-R10
- **Type:** Success
- **Priority:** High
- **Given** the 43 routes captured before the overhaul in capturas-estado-actual and the stack rebuilt from the candidates
- **When** the reviewer captures each at 390 and 1280 px in light and dark and measures the contrast of the real tokens in the browser
- **Then** every route keeps the statement of DSN-R10, every measured pair meets the DESIGN.md minimum and no route regressed against its before capture
- **Verification:** Web: Automated · Web: Manual
