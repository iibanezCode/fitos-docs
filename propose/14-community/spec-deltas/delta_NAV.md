# NAV — Shell and Hoy

## NAV

### NAV-R01 · Authenticated shell
- **Delta:** modified
- **Statement:** The shell MUST show a sidebar from 1024 px, an icon rail from 768 to 1023 px and a bottom bar below 768 px, with Hoy, Entreno, Progreso and Nutrición, the fourth tab defined in NUT-R06, and Ajustes opened from the profile. The top bar MUST show, at every size, one Comunidad button beside the Asistente button that opens /app/comunidad and the notifications bell with a single unread count that opens /app/notificaciones; Comunidad MUST NOT be a tab and MUST NOT appear a second time in the sidebar, the icon rail, the bottom bar or Hoy.

#### NAV-018 · The top bar opens Comunidad and the bell
- **Delta:** new
- **Requirement:** NAV-R01
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member at 390, 768 and 1280 px
- **When** the member opens the app and presses Comunidad and then the bell
- **Then** the top bar shows one Comunidad link to /app/comunidad beside Asistente and one bell to /app/notificaciones with its count, the title is «Comunidad», there is no second Comunidad entry in the sidebar, rail, bottom bar or Hoy, and the four tabs are unchanged
- **Verification:** Web: Automated

#### NAV-019 · Hoy carries no social card
- **Delta:** new
- **Requirement:** NAV-R01
- **Type:** Success
- **Given** a member with friends and a pending request
- **When** the member opens Hoy
- **Then** Hoy shows no friend, request or profile card and no link to /app/comunidad, and its tiles are unchanged
- **Verification:** Web: Automated

#### NAV-020 · The top bar fits at every width
- **Delta:** new
- **Requirement:** NAV-R01
- **Type:** Success
- **Priority:** High
- **Given** a member at 390, 768 and 1280 px in light and dark
- **When** the member sees the top bar with Asistente, Comunidad, the bell and the profile
- **Then** every control is visible, at least 44 px to touch, legible and not overlapping, with no horizontal scroll, and where labels do not fit the icon keeps an accessible name
- **Verification:** Web: Manual
