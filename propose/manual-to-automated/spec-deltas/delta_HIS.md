# HIS

## HIS


#### HIS-004 · Deleting a session needs confirmation
- **Delta:** modified
- **Requirement:** HIS-R01
- **Type:** Success
- **Priority:** High
- **Given** a finished session
- **When** the member confirms deleting it
- **Then** the response is 204 and history, last-time and weekly figures exclude it; without confirmation nothing is deleted
- **Verification:** Backend: Automated · Web: Automated

#### HIS-022 · The cardio history screens work at three widths
- **Delta:** modified
- **Requirement:** HIS-R03
- **Type:** Success
- **Given** a member with cardio sessions
- **When** the member opens History and a cardio detail at 1280, 768 and 390 px in light and dark and at 200% zoom
- **Then** the rows and the detail follow the shell patterns and nothing is clipped
- **Verification:** Web: Automated
