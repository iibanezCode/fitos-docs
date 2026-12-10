# RTN — Catalog and routines

## 4. Functional requirements


### RTN-R01 · Exercise catalog
- **Statement:** The catalog MUST offer about 60 strength exercises with Spanish names and stable English slugs, keep muscle group and equipment without exposing them, and match searches ignoring letter case but not accents.
- **Evidence** (internal): fitos-backend@42ccc7c889feb60cb0bea369f731f02d8ba3489b app/catalog/router.py:14 · exercises



#### RTN-001 · Search matches the Spanish name ignoring case
- **Type:** Success
- **Given** the seeded catalog
- **When** a member searches for press in lower case
- **Then** the result includes Press banca
- **Verification:** Backend: Automated


#### RTN-002 · Search does not ignore accents
- **Type:** Success
- **Given** the seeded catalog
- **When** a member searches triceps without the accent
- **Then** the Extensión de tríceps exercise is not returned and a search with the accent returns it
- **Verification:** Backend: Automated


#### RTN-003 · The seed has unique slugs and hides muscle and equipment
- **Type:** Success
- **Given** the seeded catalog
- **When** the exercises are listed
- **Then** every slug is unique and no item exposes muscle group or equipment
- **Verification:** Backend: Automated

### RTN-R02 · Create and edit routines
- **Statement:** A routine MUST have a name and at least one ordered exercise with target sets and reps; edits MUST affect only sessions started afterwards; there MUST be no delete, archive or duplicate.
- **Evidence** (internal): fitos-backend@42ccc7c889feb60cb0bea369f731f02d8ba3489b app/routines/service.py:28 · save


#### RTN-004 · A member creates a routine
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member
- **When** the member saves a routine with ordered exercises
- **Then** the response is 201 with the routine in the same order
- **Verification:** Backend: Automated


#### RTN-005 · A routine needs an exercise
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves a routine without exercises
- **Then** the response is 422
- **Verification:** Backend: Automated


#### RTN-006 · Editing a routine does not change a finished session
- **Type:** Success
- **Priority:** High
- **Given** a finished session made from a routine
- **When** the member edits the routine
- **Then** the finished session keeps its exercises and sets and the next session starts from the edited routine
- **Verification:** Backend: Automated


#### RTN-007 · Another member's routine is not found
- **Type:** Failure
- **Given** a routine of another member
- **When** a member requests it
- **Then** the response is 404
- **Verification:** Backend: Automated


#### RTN-008 · Routines are ordered by last performed then name
- **Type:** Success
- **Given** routines with different last performed dates and some never performed
- **When** the member lists routines
- **Then** the most recently performed come first, then the rest by name
- **Verification:** Backend: Automated


#### RTN-009 · The editor saves the exercises in order
- **Type:** Success
- **Given** a member in the routine editor
- **When** the member adds, reorders and removes exercises and saves
- **Then** the request carries the exercises in the final order
- **Verification:** Web: Automated


#### RTN-010 · Routines only offer Editar
- **Type:** Success
- **Given** a member viewing a routine
- **When** the member looks for actions
- **Then** only Editar is offered, with no duplicate, archive or delete
- **Verification:** Web: Manual


## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.1.0 | v0.1.0 | Delivery | RTN-001, RTN-002, RTN-003, RTN-004, RTN-005, RTN-006, RTN-007, RTN-008, RTN-009, RTN-010, RTN-R01, RTN-R02 |
