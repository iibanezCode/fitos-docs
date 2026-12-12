# COM — Comunidad

## COM

### COM-R03 · Allowlist and viewer projection
- **Delta:** modified
- **Reason:** Rate limit shared by the three routes (gives COM-078 its requirement) and the report exception of the block rule.
- **Statement:** The server MUST return to each viewer only the allowlisted fields that the viewer's relation allows (self, friend, none), with a hidden field absent and never zero; it MUST NOT expose weight, waist, measurements, nutrition, routines, imports, professional data or assistant content under any viewer or plan; a profile with nothing visible, an unknown handle, a released handle and a blocked member MUST all answer the same not-found, except that filing a report (COM-R06) still succeeds with a block in either direction; visibility and block MUST be re-checked on every request, responses MUST NOT be cached and MUST be marked noindex, and profile lookups, handle changes and friend requests MUST share one limit of 60 requests per minute per IP.

### COM-R05 · Blocks
- **Delta:** modified
- **Reason:** A block does not stop a report in either direction.
- **Statement:** A block MUST take effect immediately in both directions: it MUST remove the friendship and the pending requests, hide both profiles, delete the social notifications of the pair and prevent new requests, without telling the blocked member; the blocker MUST be able to list and remove blocks, and removing one MUST NOT restore the friendship; a block MUST NOT stop either member from filing a report against the other (see COM-R06).

### COM-R06 · Reports and audit
- **Delta:** modified
- **Reason:** A report is accepted with a block in either direction; it states what COM-079 verifies.
- **Statement:** A member MUST be able to report another member with a reason and an optional note of at most 500 characters, also when a block exists in either direction between them, answering not-found only for an unknown handle; reports MUST be limited to 5 per member per 24 hours and one open report per reporter and reported member; each report MUST be stored open with a snapshot of what the reporter could see, MUST write an audit event with pseudonyms only, MUST email the operator and MUST NOT notify anyone or change visibility, a friendship or a block; the reporter MUST get only a generic confirmation; reports and their snapshots MUST be deleted after 12 months; there MUST be no administration console or admin role; blocks and visibility changes MUST also be audited.

### COM-R08 · Notifications and the bell
- **Delta:** modified
- **Reason:** Neutral wording.
- **Statement:** Friend requests and their acceptance MUST create in-app notifications in the social group and no other community event MUST create a notification; the member MUST be able to list them newest first in pages, read the single unread count and mark some or all as read; the bell MUST show one unread count with no per-type badges, capped as 99+, and `/app/notificaciones` MUST list the notifications grouped by type with a mark-all-read action and an empty state; there MUST be no streak-pressure notification.

#### COM-074 · The concept files are complete
- **Delta:** modified
- **Requirement:** COM-R11
- **Reason:** Neutral wording.
- **Type:** Success
- **Given** the concept manifest of Comunidad
- **When** the design gates test reads it
- **Then** it lists the Comunidad concepts with viewports 390 and 1280, themes light and dark, the states empty, loading, error and saved, Spanish copy, semantic tokens and no hex colors
- **Verification:** Web: Automated

#### COM-075 · The Comunidad concepts are accepted
- **Delta:** modified
- **Requirement:** COM-R11
- **Reason:** Neutral wording and no schedule of the original tasks.
- **Type:** Success
- **Priority:** High
- **Given** the concepts of Comunidad: friend list without rank, requests, public profile preview, privacy controls, block and report sheets, the private state and the safe not-found
- **When** they are reviewed against the design gates and DESIGN.md
- **Then** each meets the gates with no playful or gamified language, reuses the canvas, cards and scale, and is listed in DESIGN.md generatedConcepts with an acceptance date
- **Verification:** Web: Manual
