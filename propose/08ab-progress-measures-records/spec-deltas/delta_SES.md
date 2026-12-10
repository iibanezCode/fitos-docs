# SES — Session logging

## SES

### SES-R03 · Finish a session
- **Delta:** modified
- **Statement:** Finishing MUST require at least one completed set, each completed set MUST have reps above zero and a load of zero or more, a zero-load set MUST add zero volume, pending sets MUST be dropped and the summary MUST show duration, sets and volume and the records the session beats as defined by TRP.

#### SES-010 · Finishing returns the summary
- **Delta:** modified
- **Requirement:** SES-R03
- **Type:** Success
- **Priority:** High
- **Given** a draft with completed sets
- **When** the member finishes it
- **Then** the response is 201 with duration, sets, volume and the list of beaten records, empty when none, and the draft is deleted
- **Verification:** Backend: Automated
