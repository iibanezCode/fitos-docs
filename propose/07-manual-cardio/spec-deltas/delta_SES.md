# SES — Session logging

## SES

### SES-R01 · Session draft
- **Delta:** modified
- **Statement:** A member MUST have at most one draft, strength or cardio, with an integer version; starting a strength routine MUST create one pending set per target set with the target reps and an empty load, and starting a cardio routine MUST create one idle entry per item; a draft MUST be resumable on another device.

### SES-R07 · Strength and cardio never mix
- **Delta:** new
- **Statement:** A session MUST be strength or cardio, fixed when it starts: a strength draft MUST accept only strength exercises and a cardio draft only cardio entries, a start with a kind and a routine or with an unknown kind MUST be rejected, and one draft per member MUST hold whichever kind either is; the last time of an exercise MUST exist only for strength exercises.

#### SES-042 · One draft per member whatever its kind
- **Delta:** new
- **Requirement:** SES-R07
- **Type:** Failure
- **Priority:** High
- **Given** a member with a strength draft and another member with a cardio draft
- **When** the first starts a cardio draft and the second starts a strength session from a routine
- **Then** each answer is 409 draft_exists with the existing draft of the other kind and no second draft is created
- **Verification:** Backend: Automated

#### SES-043 · A strength draft stays strength
- **Delta:** new
- **Requirement:** SES-R07
- **Type:** Success
- **Priority:** High
- **Given** a free strength draft
- **When** the member reads it, saves it with the cardio exercise Correr, saves it with entries and finishes it with a completed set
- **Then** the draft has kind strength and entries [], the first save answers 422 wrong_kind, the second 422 draft_kind_mismatch and the finish summary has kind strength with its sets, volume and new_records
- **Verification:** Backend: Automated

#### SES-044 · An invalid start is rejected
- **Delta:** new
- **Requirement:** SES-R07
- **Type:** Failure
- **Given** a member with a cardio routine and no draft
- **When** the member starts with the routine and the kind cardio, and with the kind yoga
- **Then** both answer 422 invalid_start and no draft is created
- **Verification:** Backend: Automated

#### SES-045 · There is no last time for a cardio exercise
- **Delta:** new
- **Requirement:** SES-R07
- **Type:** Failure
- **Given** a member with a finished cardio session with Correr
- **When** the member asks for the last time of Correr
- **Then** the response is 404
- **Verification:** Backend: Automated
