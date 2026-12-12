# DSN — Design system

## DSN

### DSN-R01 · Theme tokens and contrast
- **Delta:** new
- **Statement:** The web MUST define the 24 semantic color roles of DESIGN.md v3.0 in light (wood, without white surfaces) and dark (warm charcoal), with every text pair at least 4.5:1 and every control outline and graphic pair at least 3:1 as DESIGN.md lists them; both themes MUST define the same shadow, halo and scrim tokens in tokens.css, and scale.css MUST hold the theme-independent motion, type scale, control height, z-index, radius and icon tokens; feature CSS MUST use only defined tokens and MUST NOT contain hex, rgb or rgba colors.

#### DSN-001 · The palette meets the measured contrasts
- **Delta:** new
- **Requirement:** DSN-R01
- **Type:** Success
- **Priority:** High
- **Given** tokens.css with the light and dark blocks
- **When** the token test measures the pairs that DESIGN.md v3.0 lists
- **Then** the 24 roles exist in both themes as six-digit hex, every text pair reaches 4.5:1, every outline and graphic pair reaches 3:1, and no light surface role is white
- **Verification:** Web: Automated

#### DSN-002 · Both themes define the same depth tokens
- **Delta:** new
- **Requirement:** DSN-R01
- **Type:** Success
- **Given** tokens.css and scale.css
- **When** the token test reads the light and dark blocks and scale.css
- **Then** both themes define the same shadow, halo and scrim names, and scale.css defines the motion, type scale, control height, z-index, radius and icon tokens once, outside the theme blocks
- **Verification:** Web: Automated

#### DSN-003 · Feature CSS uses only defined tokens
- **Delta:** new
- **Requirement:** DSN-R01
- **Type:** Failure
- **Given** every CSS file under app
- **When** the style test resolves each var() reference and looks for raw colors
- **Then** every reference names a token defined in tokens.css, scale.css or ui.css, so --status-error, --text, --surface and --border no longer appear, and no feature CSS contains a hex, rgb or rgba color
- **Verification:** Web: Automated

### DSN-R02 · Typography
- **Delta:** new
- **Statement:** The web MUST load Fraunces and Figtree with next/font/google as --font-fraunces and --font-figtree, set headings and figures in Fraunces with tabular numbers and text and controls in Figtree, and MUST NOT load Geist or Newsreader; the concepts of propose 01 MUST use the same variables instead of loading their own fonts.

#### DSN-004 · The layout loads only Fraunces and Figtree
- **Delta:** new
- **Requirement:** DSN-R02
- **Type:** Success
- **Given** the root layout
- **When** the layout test renders it
- **Then** the document carries the --font-fraunces and --font-figtree variables, base.css sets headings and figures in Fraunces with tabular numbers and the body in Figtree, and neither Geist nor Newsreader is imported
- **Verification:** Web: Automated

#### DSN-005 · The 01 concepts use the new font variables
- **Delta:** new
- **Requirement:** DSN-R02
- **Type:** Success
- **Given** the nine concept files of docs/design/concepts/01
- **When** the design gates test reads them
- **Then** each uses --font-fraunces and --font-figtree, none loads Geist or Newsreader or redefines their variables, and the gates still pass
- **Verification:** Web: Automated

### DSN-R03 · Motion
- **Delta:** new
- **Statement:** Every transition and animation of the web MUST use the motion tokens and MUST run only when the member does not prefer reduced motion.

#### DSN-006 · Motion stops under reduced motion
- **Delta:** new
- **Requirement:** DSN-R03
- **Type:** Success
- **Given** every CSS file under app
- **When** the style test reads each transition and animation
- **Then** each is declared inside a no-preference reduced-motion query or is cancelled under reduce, and its duration and easing come from the motion tokens
- **Verification:** Web: Automated

### DSN-R04 · Shared component layer
- **Delta:** new
- **Statement:** Screens MUST build buttons, button links, icon buttons, cards, list rows, figures, meters, rings, fields, selects, text areas, number fields, dialogs, confirmations, sheets, segmented controls, tabs, badges, chips, callouts, empty and loading states, toasts, page headers, charts with their tables, macro lines, action bars, avatars, tooltips, spinners and timers only from app/ui, styled in ui.css with ui- classes; a consistency test MUST fail on a direct button, input, select, textarea or dialog element, or a button, field or dialog style, outside app/ui, except in listed files that each name the task that removes them, and the list MUST be empty at delivery.

#### DSN-007 · A direct control outside app/ui fails the check
- **Delta:** new
- **Requirement:** DSN-R04
- **Type:** Failure
- **Priority:** High
- **Given** a fixture screen with a direct button element and a field style in its CSS, and the same screen built with Button and Field
- **When** the consistency test checks both
- **Then** the first fails naming the file, the element and the style, and the second passes
- **Verification:** Web: Automated

#### DSN-008 · Every exception names its task
- **Delta:** new
- **Requirement:** DSN-R04
- **Type:** Success
- **Given** the exceptions list of the consistency test
- **When** the test reads it
- **Then** each entry is an existing file with a direct element or style and names a task of this propose that removes it, and a file without violations cannot stay listed
- **Verification:** Web: Automated

#### DSN-009 · No exception remains
- **Delta:** new
- **Requirement:** DSN-R04
- **Type:** Success
- **Priority:** High
- **Given** the web at the end of the propose
- **When** the consistency test runs
- **Then** the exceptions list is empty and no file under app outside app/ui has a direct control element or a button, field or dialog style
- **Verification:** Web: Automated

### DSN-R05 · Component catalog
- **Delta:** new
- **Statement:** /app/design MUST show every app/ui component with each variant and state, in a light and a dark panel side by side, only to a signed-in member, without an entry in any navigation, with noindex and without member data.

#### DSN-010 · The catalog shows every component
- **Delta:** new
- **Requirement:** DSN-R05
- **Type:** Success
- **Given** the components exported by app/ui
- **When** the catalog page renders
- **Then** each exported component appears with its variants and its busy, disabled, empty and error states where it has them, once in a light panel and once in a dark panel
- **Verification:** Web: Automated · Web: Manual

#### DSN-011 · The catalog is private and unlisted
- **Delta:** new
- **Requirement:** DSN-R05
- **Type:** Success
- **Given** a visitor and a signed-in member
- **When** each opens /app/design
- **Then** the visitor is sent to log in, the member sees the catalog, the page declares noindex and no sidebar, rail, bottom bar or top bar entry links to it
- **Verification:** Web: Automated

### DSN-R06 · Dialogs and sheets
- **Delta:** new
- **Statement:** Every dialog, confirmation and sheet MUST use the shared Dialog on a native dialog element opened with showModal, with an accessible name, Escape and the backdrop closing it unless an action is running, focus moved inside on opening and returned to the control that opened it, a bottom sheet below 768 px and a centered dialog from 768 px; confirmations MUST use ConfirmDialog and no screen MUST call window.confirm.

#### DSN-012 · The shared dialog handles focus and closing
- **Delta:** new
- **Requirement:** DSN-R06
- **Type:** Success
- **Priority:** High
- **Given** a screen that opens a Dialog from a button, with jsdom falling back to the open attribute
- **When** the member opens it, tabs through it, presses Escape, opens it again and clicks the backdrop, and opens it while its action is running
- **Then** it is a dialog element with aria-modal and an accessible name, focus starts inside and stays inside, Escape and the backdrop close it and focus returns to the button, and while the action runs neither closes it
- **Verification:** Web: Automated

#### DSN-013 · One dialog implementation remains
- **Delta:** new
- **Requirement:** DSN-R06
- **Type:** Success
- **Given** the screens of the web
- **When** the consistency test looks for dialog elements, role dialog or alertdialog, focus traps and window.confirm outside app/ui
- **Then** none remains, and every sheet and confirmation of INVENTARIO §5 opens through Dialog, ConfirmDialog or Sheet
- **Verification:** Web: Automated

#### DSN-014 · Every sheet and dialog works at both widths
- **Delta:** new
- **Requirement:** DSN-R06
- **Type:** Success
- **Given** each sheet and dialog of the web in the demo, with Bloquear, Reportar and the scanner opened where the environment allows
- **When** the reviewer opens and closes each at 390 and 1280 px in light and dark
- **Then** each is a bottom sheet at 390 and centered at 1280, with the scrim behind it, Escape and the backdrop closing it, focus returning to its opener and its actions raised
- **Verification:** Web: Manual

### DSN-R07 · Charts
- **Delta:** new
- **Statement:** Charts MUST be own SVG components from app/ui that put the current figure first and draw the chart in a carved well that fills its frame at every width, with at most four series, direct labels, a text summary and «Ver datos»; a point MUST show its value and date on hover, on touch and with the arrow keys, Escape MUST hide it, and the entry animation MUST run only without reduced motion. There MUST be no range selector, projection or prediction band.

#### DSN-015 · A point shows its value on hover, touch and keys
- **Delta:** new
- **Requirement:** DSN-R07
- **Type:** Success
- **Priority:** High
- **Given** the weight chart with twelve points and the weekly volume chart
- **When** the member moves the pointer over a point, touches another, focuses the chart and presses the arrow keys, then Escape
- **Then** a raised label shows the value with its unit and the date of the point under the pointer or the key, the arrows move one point at a time without leaving the series, and Escape hides the label
- **Verification:** Web: Automated

#### DSN-016 · Every chart has a summary and a table
- **Delta:** new
- **Requirement:** DSN-R07
- **Type:** Success
- **Given** every chart of Progreso, Hoy and the assistant
- **When** the chart test renders them
- **Then** each is an image with a text summary, offers «Ver datos» with a table of its values, draws at most four series with direct labels and uses tokens for every color
- **Verification:** Web: Automated

#### DSN-017 · The plot fills its frame at every width
- **Delta:** new
- **Requirement:** DSN-R07
- **Type:** Success
- **Given** the Cuerpo and Entreno charts in the demo
- **When** the reviewer opens them at 390, 768 and 1280 px in light and dark
- **Then** each plot spans its well with the first and last dates at its ends, the axis labels keep their size, the ticks are round numbers and nothing is clipped
- **Verification:** Web: Manual

### DSN-R08 · Identity and metadata
- **Delta:** new
- **Statement:** The web MUST show the logo lockup in the sidebar and the compact mark in the mobile top bar and on the public screens, serve app/icon.svg with a light Fraunces F on a rounded sage square and its dark variant, serve an apple touch icon from the approved app icon, declare a theme color for light and for dark, viewport-fit cover and the color scheme, and MUST NOT serve a web manifest.

#### DSN-018 · The document declares the theme color, viewport and icons
- **Delta:** new
- **Requirement:** DSN-R08
- **Type:** Success
- **Given** the root layout and the app folder
- **When** the metadata test reads them
- **Then** the viewport declares viewport-fit cover, the color scheme and a theme color for light and one for dark from the canvas tokens, app/icon.svg and the apple touch icon exist, and no manifest is declared or served
- **Verification:** Web: Automated

#### DSN-019 · The shell and public screens show the logo
- **Delta:** new
- **Requirement:** DSN-R08
- **Type:** Success
- **Given** a signed-in member at 1280 and 390 px and a visitor on login
- **When** each screen renders
- **Then** the sidebar shows the lockup named FitOS, the mobile top bar and login show the mark named FitOS, and no screen shows the old text wordmark
- **Verification:** Web: Automated

### DSN-R09 · Error and loading pages
- **Delta:** new
- **Statement:** An unknown route MUST answer 404 with a Spanish not-found page, inside the shell under /app; a screen that fails MUST show an error with Reintentar and Ir a Hoy while the shell stays; a failure of the root layout MUST show a page with the logo and Recargar; a route that loads MUST show a carved skeleton with a hidden «Cargando…» status; none MUST show a stack trace or an internal code.

#### DSN-020 · An unknown route shows the Spanish not-found page
- **Delta:** new
- **Requirement:** DSN-R09
- **Type:** Failure
- **Given** a visitor on /no-existe and a signed-in member on /app/no-existe
- **When** each page renders
- **Then** both answer 404, the visitor sees «No encontramos esta página» with the logo and Ir a Hoy, and the member sees «Esta página no existe» inside the shell with Ir a Hoy
- **Verification:** Web: Automated · Web: Manual

#### DSN-021 · A failing screen offers Reintentar
- **Delta:** new
- **Requirement:** DSN-R09
- **Type:** Failure
- **Given** a screen under /app whose render throws
- **When** the error boundary renders and the member presses Reintentar
- **Then** the shell stays, a callout says «No se ha podido cargar esta pantalla» with Reintentar and Ir a Hoy and no stack trace, and Reintentar calls reset
- **Verification:** Web: Automated

#### DSN-022 · The global error offers Recargar
- **Delta:** new
- **Requirement:** DSN-R09
- **Type:** Failure
- **Given** a failure of the root layout
- **When** the global error page renders
- **Then** it renders its own html and body in Spanish with the logo, «Algo ha fallado» and a Recargar button, and no stack trace
- **Verification:** Web: Automated

#### DSN-023 · A loading route shows the skeleton
- **Delta:** new
- **Requirement:** DSN-R09
- **Type:** Success
- **Given** a route under /app that is still loading
- **When** its loading page renders
- **Then** the shell stays, carved skeleton blocks are hidden from assistive technology and a visually hidden status says «Cargando…», and the pulse runs only without reduced motion
- **Verification:** Web: Automated

### DSN-R10 · Visual pass
- **Delta:** new
- **Statement:** Every route MUST follow DESIGN.md v3.0 at 390 and 1280 px in light and dark: content carved, actions raised, the title once, colored text in action-text or attention-text, no text on surface-sunken, focus visible, no horizontal scroll and nothing clipped.

#### DSN-024 · The shell and Ajustes follow v3.0
- **Delta:** new
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** a signed-in member in the demo
- **When** the reviewer opens Hoy, the four Ajustes screens, Notificaciones and the catalog at 390 and 1280 px in light and dark
- **Then** the sidebar, the floating bottom bar, the top bar and Ajustes follow DESIGN.md v3.0, the active tab is carved and the screens keep the statement of DSN-R10
- **Verification:** Web: Manual

#### DSN-025 · Hoy follows v3.0
- **Delta:** new
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** the demo member and a new member without data
- **When** the reviewer opens Hoy and the streak detail at 390 and 1280 px in light and dark
- **Then** both match the accepted Hoy concept and keep the statement of DSN-R10
- **Verification:** Web: Manual

#### DSN-026 · Nutrición follows v3.0
- **Delta:** new
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** the demo member
- **When** the reviewer opens Día, Añadir alimento with its modes and sources, Comidas, Objetivo, Recetas, a recipe, the recipe editor and every nutrition sheet at 390 and 1280 px in light and dark
- **Then** each keeps the statement of DSN-R10, Día's summary no longer shows content through it, Editar and Eliminar differ and invalid fields show the danger color
- **Verification:** Web: Manual

#### DSN-027 · Progreso follows v3.0
- **Delta:** new
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** the demo member, a member without measurements and a member without a goal
- **When** the reviewer opens Cuerpo, the goal sheet, the measurement sheet and the Entreno segment at 390 and 1280 px in light and dark
- **Then** each matches the accepted Progreso concept and keeps the statement of DSN-R10
- **Verification:** Web: Manual

#### DSN-028 · Entreno follows v3.0
- **Delta:** new
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** the demo member with routines, sessions, a strength draft and a cardio draft
- **When** the reviewer opens Entreno, Rutinas, a routine, the editor, Ejercicios, an exercise, the session logger, the cardio logger with its stopwatch, the manual cardio form, a session detail and the history at 390 and 1280 px in light and dark
- **Then** each keeps the statement of DSN-R10, the finish actions float above the content and the safe area, and Registrar cardio is a styled button link
- **Verification:** Web: Manual

#### DSN-029 · Asistente follows v3.0
- **Delta:** new
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** the assistant on with the fake provider, a conversation with figures and sources, a pending proposal and a degraded reply
- **When** the reviewer opens Asistente at 390 and 1280 px in light and dark
- **Then** it matches the accepted Asistente concept, the proposal card is legible in dark and the screen keeps the statement of DSN-R10
- **Verification:** Web: Manual

#### DSN-030 · Comunidad follows v3.0
- **Delta:** new
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** two demo members who follow each other, with a request, a notification and a public profile
- **When** the reviewer opens Comunidad, a profile, Solicitudes, Notificaciones and the Bloquear and Reportar sheets at 390 and 1280 px in light and dark
- **Then** each keeps the statement of DSN-R10 and the default button is the same as in the rest of the web
- **Verification:** Web: Manual

#### DSN-031 · Auth, onboarding and Cuenta follow v3.0
- **Delta:** new
- **Requirement:** DSN-R10
- **Type:** Success
- **Given** a visitor and a new member
- **When** the reviewer opens login, registro, check your email, password recovery, onboarding and the four Ajustes screens at 390 and 1280 px in light and dark
- **Then** the cards are carved, the fields carved with the border-strong outline, the primary action raised with its halo, the logo shown, and each keeps the statement of DSN-R10
- **Verification:** Web: Manual

#### DSN-032 · Every route follows v3.0
- **Delta:** new
- **Requirement:** DSN-R10
- **Type:** Success
- **Priority:** High
- **Given** the 43 routes captured before the overhaul in capturas-estado-actual and the stack rebuilt from the candidates
- **When** the reviewer captures each at 390 and 1280 px in light and dark and measures the contrast of the real tokens in the browser
- **Then** every route keeps the statement of DSN-R10, every measured pair meets the DESIGN.md minimum and no route regressed against its before capture
- **Verification:** Web: Manual
