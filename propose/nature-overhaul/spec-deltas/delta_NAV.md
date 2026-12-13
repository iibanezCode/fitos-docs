# NAV — Shell and Hoy

## NAV

### NAV-R01 · Authenticated shell
- **Delta:** modified
- **Statement:** The shell MUST show a sidebar from 1024 px, an icon rail from 768 to 1023 px and a bottom bar below 768 px, with Hoy, Entreno, Progreso and Nutrición and nothing else, the fourth tab defined in NUT-R06; the bottom bar MUST float above the content inside the safe area on its own layer, and the active destination MUST read as carved in every navigation. The top bar MUST show, at every size, one Comunidad button beside the Asistente button that opens /app/comunidad, the notifications bell with a single unread count that opens /app/notificaciones, and the profile control that opens Ajustes, each at least 44 px to touch with an accessible name, and MUST NOT repeat the title of the screen; Comunidad MUST NOT be a tab and MUST NOT appear a second time in the sidebar, the icon rail, the bottom bar or Hoy, and the profile MUST NOT appear a second time in the sidebar or the icon rail.

### NAV-R02 · Tab state
- **Delta:** modified
- **Statement:** Each tab MUST keep its own stack and scroll, in-tab state MUST be addressable by URL, and the logger MUST hide the bottom bar while a draft is open; moving between screens MUST keep the shell mounted while the session is checked again in the background, and only a 401 MUST leave the screen, to log in with the screen as next.

### NAV-R03 · Hoy
- **Delta:** modified
- **Statement:** Hoy MUST show the header, the Entreno, Nutrición and Progreso cards and today's timeline. The Entreno card MUST show this week's sessions against the target as a ring with the weekly volume and carry the training streak as a badge of completed weeks that opens its detail with the current streak, the best streak, this week's progress against the target and the rule in plain language. The Nutrición card MUST show today's kcal against the daily target with the remaining kcal and protein, carbohydrate and fat meters, the totals without meters and a quiet link to set a target when there is no target, and a short line with Añadir comida when nothing is logged today. The Progreso card MUST show the latest weight with its 14-day change and the trend as a sparkline, or «Sin tendencia todavía» with fewer than three measurements in those days, «Sin mediciones» without any measurement, and with a weight goal «Faltan N kg» with a meter or «Meta alcanzada». The empty state with the shortcut Crear tu primera rutina MUST appear only while the member has no completed sessions. Hoy MUST NOT show a next-session card.

#### NAV-014 · Hoy shows the latest weight and its change
- **Delta:** modified
- **Requirement:** NAV-R03
- **Type:** Success
- **Given** a member with measurements today and in the last 14 days, and a member with one measurement
- **When** each opens Hoy
- **Then** the first sees the latest weight, the 14-day change, the trend as a sparkline and the waist only if recorded, and the second sees the latest weight with «Sin tendencia todavía» and no sparkline
- **Verification:** Web: Automated

#### NAV-040 · Hoy shows the week against the target as a ring
- **Delta:** new
- **Requirement:** NAV-R03
- **Type:** Success
- **Given** a member with a target of 3, 4 sessions this week and 30589 kg of volume, and a member with no sessions this week
- **When** each opens Hoy
- **Then** the first sees a full ring read as «4 de 3 sesiones» with «30.589 kg» of volume, and the second an empty ring read as «0 de 3 sesiones»
- **Verification:** Web: Automated

#### NAV-041 · Hoy shows today's kcal and macros against the target
- **Delta:** new
- **Requirement:** NAV-R03
- **Type:** Success
- **Priority:** High
- **Given** a member with a target of 2180 kcal, 140 g protein, 240 g carbohydrates and 70 g fat, and 1480 kcal, 96 g, 148 g and 34 g logged today
- **When** the member opens Hoy
- **Then** the Nutrición card shows 1.480 of 2.180 kcal as a ring, «700 kcal restantes» and three meters with 96 / 140 g, 148 / 240 g and 34 / 70 g, and links to Nutrición
- **Verification:** Web: Automated

#### NAV-042 · Without a target Hoy shows the totals
- **Delta:** new
- **Requirement:** NAV-R03
- **Type:** Success
- **Given** a member without a daily target and 1480 kcal logged today
- **When** the member opens Hoy
- **Then** the Nutrición card shows «1.480 kcal hoy» and the grams of each macro without ring or meters, and a quiet link to set a target
- **Verification:** Web: Automated

#### NAV-043 · Without entries Hoy offers Añadir comida
- **Delta:** new
- **Requirement:** NAV-R03
- **Type:** Success
- **Given** a member with a target and nothing logged today, and a member whose day fails to load
- **When** each opens Hoy
- **Then** the first sees an empty ring, «Aún no has registrado comidas hoy» and Añadir comida, and the second sees the card's error with a retry while the other cards stay
- **Verification:** Web: Automated

#### NAV-044 · Hoy shows what remains to the weight goal
- **Delta:** new
- **Requirement:** NAV-R03
- **Type:** Success
- **Given** a member with a goal of 77.0 kg, 2.3 kg remaining and progress 0.5, a member who reached the goal and a member who shows weights in lb
- **When** each opens Hoy
- **Then** the first sees «Meta 77,0 kg», «Faltan 2,3 kg» and a half-full meter, the second «Meta alcanzada» with a full meter, the third the same figures in lb, and a member without a goal sees neither
- **Verification:** Web: Automated

#### NAV-045 · Hoy shows no next-session card
- **Delta:** new
- **Requirement:** NAV-R03
- **Type:** Success
- **Given** a member with active routines
- **When** the member opens Hoy
- **Then** no card proposes a next session or an estimated duration, and the only actions are the card links, the streak badge and the empty-state shortcut
- **Verification:** Web: Automated

#### NAV-046 · Moving between screens keeps the shell
- **Delta:** new
- **Requirement:** NAV-R02
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member on Hoy, and the same member whose session expires before the next move
- **When** the member goes to Entreno and then to Progreso with a segment in the URL
- **Then** the shell, its top bar and its navigation stay mounted, «Comprobando tu sesión…» never replaces them, the session is checked again on each move, and after the expiry the move ends on log in with the screen as next
- **Verification:** Web: Automated

#### NAV-047 · The bottom bar floats inside the safe area
- **Delta:** new
- **Requirement:** NAV-R01
- **Type:** Success
- **Given** a member below 768 px
- **When** the shell renders and the member scrolls to the end of a long screen
- **Then** the bottom bar floats on its own layer with the safe-area inset, the active tab is carved, and the last content stays reachable above it
- **Verification:** Web: Automated · Web: Manual

#### NAV-048 · Each screen shows its title once
- **Delta:** new
- **Requirement:** NAV-R01
- **Type:** Success
- **Given** Hoy, Entreno, Nutrición, Progreso, Asistente, Comunidad and Ajustes
- **When** each renders in the shell
- **Then** each has one h1, the top bar shows no section title, and Hoy does not repeat «Hoy» as a heading of its cards
- **Verification:** Web: Automated

### NAV-R04 · Design gates
- **Delta:** modified
- **Statement:** Each new or redesigned screen MUST have an accepted concept at 390 and 1280 px in light and dark, using semantic tokens, showing empty, loading, error and saved states, with Spanish copy at final length and any deviation from DESIGN.md recorded; the concepts of the visual overhaul MUST live in docs/design/concepts/nature-overhaul.

#### NAV-049 · The overhaul concepts are accepted
- **Delta:** new
- **Requirement:** NAV-R04
- **Type:** Success
- **Given** the concept files of docs/design/concepts/nature-overhaul for the error pages, Hoy, Progreso and Asistente, built from the mockups the product owner accepted on 2026-12-12
- **When** the design gates test reads them and the reviewer checks each against the gates
- **Then** each meets the gates, records its acceptance in its manifest, draws the states listed in its mockup, and DESIGN.md generatedConcepts lists it with its own line
- **Verification:** Web: Automated · Web: Manual

### NAV-R05 · Color scheme
- **Delta:** modified
- **Reason:** Evidence refreshed to the cookie theme script (statement unchanged).
- **Statement:** The web MUST use the light theme by default and the dark theme only when it is chosen, with no automatic mode that follows the system. The last choice on a browser MUST be kept in a cookie and applied by a script before the first paint on every screen, the public ones included, so that no other theme is painted first; a signed-in member's saved choice (ACC-R03) MUST take precedence and update the cookie.
- **Evidence** (internal):
  - fitos-web@e4c3fbc16a2465f7a429beda06e92cc35de7cb1c app/design/tokens.css:37 · data-theme
  - fitos-web@e4c3fbc16a2465f7a429beda06e92cc35de7cb1c app/design/theme.ts:21 · themeScript
  - fitos-web@e4c3fbc16a2465f7a429beda06e92cc35de7cb1c app/account/ProfileProvider.tsx:11 · theme

#### NAV-011 · Public screens use the last chosen theme
- **Delta:** modified
- **Requirement:** NAV-R05
- **Type:** Success
- **Given** a visitor whose browser has no theme cookie and one whose cookie holds dark, both with the system set to dark
- **When** each opens login and registro
- **Then** the first sees the light theme and the second the dark theme, whatever the system prefers
- **Verification:** Web: Automated · Web: Manual

#### NAV-050 · The chosen theme is painted first
- **Delta:** new
- **Requirement:** NAV-R05
- **Type:** Success
- **Priority:** High
- **Given** a member whose saved theme is dark on a browser with the system set to light and no cookie, and the same member after choosing light in Preferencias
- **When** the member opens Hoy, reloads and logs out
- **Then** the first load applies dark as soon as the profile arrives and stores it in the cookie, every later paint, login included, starts in the stored theme before hydration without showing the other, and after choosing light the cookie and the next paint are light
- **Verification:** Web: Automated · Web: Manual

### NAV-R08 · Shell controls are styled and reachable
- **Delta:** modified
- **Statement:** Cerrar sesión MUST be a styled secondary button of at least 44 px at the end of Ajustes and nowhere else, and every button and link the member presses MUST be at least 44 px to touch (the Cuerpo and Entreno links of Progreso, the inline links of the screens and Editar in a routine included), with no inline link squeezed between two buttons.

#### NAV-035 · Cerrar sesión lives at the end of Ajustes
- **Delta:** modified
- **Requirement:** NAV-R08
- **Type:** Success
- **Given** a signed-in member on Hoy, Entreno and Ajustes at 390, 768 and 1280 px in light and dark
- **When** the member looks for Cerrar sesión and presses it
- **Then** it appears only at the end of Ajustes, as a secondary styled button of at least 44 px with the shell typography, Hoy and Entreno no longer show it at their foot, and pressing it ends the session
- **Verification:** Web: Automated · Web: Manual
