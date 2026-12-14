# COM

## COM


#### COM-076 · Comunidad works at every width and theme
- **Delta:** modified
- **Requirement:** COM-R11
- **Type:** Success
- **Priority:** High
- **Given** Comunidad and the public page built
- **When** they are used at 390, 360, 768 and 1280 px, in light and dark and at 200% zoom, including the friend rows and the Bloquear and Reportar sheets
- **Then** no screen overflows horizontally or loses an action, a handle stays on one line and is shortened with an ellipsis when it does not fit, in Amigos, Solicitudes and Miembros bloqueados, the date of a request stays on one line or under its handle and never breaks into several lines, also at 768 px, avatars keep their size with the initials centred, the sheets are modal, text stays legible and focus order follows the visual order
- **Verification:** Web: Automated

#### COM-075 · The Comunidad concepts are accepted
- **Delta:** modified
- **Requirement:** COM-R11
- **Type:** Success
- **Priority:** High
- **Given** the concepts of Comunidad: friend list without rank, requests, public profile preview, privacy controls, block and report sheets, the private state and the safe not-found
- **When** they are reviewed against the design gates and DESIGN.md
- **Then** each meets the gates with no playful or gamified language, reuses the canvas, cards and scale, and is listed in DESIGN.md generatedConcepts with an acceptance date
- **Verification:** Web: Automated

#### COM-077 · Compose passes the community settings
- **Delta:** modified
- **Requirement:** COM-R12
- **Type:** Success
- **Given** the compose project and `.env.example`
- **When** the stack starts with and without the variables
- **Then** the backend receives FITOS_OPERATOR_EMAIL, defaulting to operator@fitos.local, and FITOS_PUBLIC_PROFILE_ENABLED, defaulting to false, the web receives neither, and `.env.example` documents both
- **Verification:** Infra: Automated
