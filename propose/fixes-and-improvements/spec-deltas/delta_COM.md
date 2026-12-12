# COM — Community

## COM

#### COM-079 · A report works with a block in either direction
- **Delta:** new
- **Requirement:** COM-R06
- **Type:** Success
- **Priority:** High
- **Given** the members `ana` and `bea`, with a block between them in one direction and then in the other
- **When** `ana` reports `bea` and then `bea` reports `ana`
- **Then** both answers are 201, each report is stored open with its audit and with a null snapshot, because the reporter could see nothing of the reported member at that moment, and neither member is notified
- **Verification:** Backend: Automated

#### COM-069 · The block sheet explains its consequences
- **Delta:** modified
- **Requirement:** COM-R10
- **Type:** Success
- **Priority:** High
- **Given** a member on the row of the friend `bea`
- **When** the member chooses Bloquear
- **Then** a modal sheet with a focus trap, closed by Escape and returning the focus to its button says friendship and requests are removed, neither sees the other and it can be undone from the blocked list, `bea` is not told, and nothing happens until the confirmation
- **Verification:** Web: Automated

#### COM-070 · The report sheet collects a reason and confirms generically
- **Delta:** modified
- **Requirement:** COM-R10
- **Type:** Success
- **Given** a member who opens Reportar on the profile of `bea`
- **When** the member picks the reason Spam, types a note of 501 characters, shortens it and sends it
- **Then** a modal sheet with a focus trap, closed by Escape and returning the focus to its button offers the five reasons, the note counter stops at 500, a successful send shows «Hemos recibido tu reporte» without any outcome, and 409 report_open and 429 rate_limited show their own messages
- **Verification:** Web: Automated

#### COM-080 · A friend row keeps its handle and avatar
- **Delta:** new
- **Requirement:** COM-R10
- **Type:** Success
- **Given** a friend with the handle `agente_cv1`
- **When** Amigos shows the row at 390, 360 and 1280 px
- **Then** the handle is one unbroken text, the avatar keeps its size, and Quitar, Bloquear and Reportar are behind a single Más acciones control of at least 44 px
- **Verification:** Web: Automated

#### COM-076 · Comunidad works at every width and theme
- **Delta:** modified
- **Requirement:** COM-R11
- **Type:** Success
- **Priority:** High
- **Given** Comunidad and the public page built
- **When** they are used at 390, 360, 768 and 1280 px, in light and dark and at 200% zoom, including the friend rows and the Bloquear and Reportar sheets
- **Then** no screen overflows horizontally or loses an action, a handle stays on one line and is shortened with an ellipsis when it does not fit, in Amigos, Solicitudes and Miembros bloqueados, the date of a request stays on one line or under its handle and never breaks into several lines, also at 768 px, avatars keep their size with the initials centred, the sheets are modal, text stays legible and focus order follows the visual order
- **Verification:** Web: Manual

#### COM-081 · A member sees their own public page without a biography
- **Delta:** new
- **Requirement:** COM-R10
- **Type:** Success
- **Given** a member with no biography who opens their own page /u/<handle>
- **When** the page loads and the API answers 200 with the relation self and a null bio
- **Then** the page shows the name, the initials avatar and what the member shares, with no error message
- **Verification:** Web: Automated
