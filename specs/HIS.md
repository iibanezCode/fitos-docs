# HIS — History and progress

## 4. Functional requirements


### HIS-R01 · Session history
- **Statement:** History MUST list finished sessions newest first, show the detail of the member's own sessions, and delete a session after confirmation so that it no longer counts.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/history/router.py:14 · sessions
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/history/router.py:27 · remove
  - fitos-web@fd31e13cfb3daf73e0c12253b8109a4e156a18b6 app/history/ConfirmDelete.tsx:5 · ConfirmDelete



#### HIS-001 · Finished sessions are listed newest first
- **Type:** Success
- **Priority:** High
- **Given** finished sessions on different days
- **When** the member lists history
- **Then** they appear newest first with routine, duration, sets and volume
- **Verification:** Backend: Automated


#### HIS-002 · The detail shows exercises and sets
- **Type:** Success
- **Given** a finished session
- **When** the member opens its detail
- **Then** completed sets, volume per exercise and notes are shown
- **Verification:** Backend: Automated


#### HIS-003 · Another member's or a deleted session is not found
- **Type:** Failure
- **Given** a session of another member and a deleted session
- **When** a member requests each
- **Then** both answer 404
- **Verification:** Backend: Automated


#### HIS-004 · Deleting a session needs confirmation
- **Type:** Success
- **Priority:** High
- **Given** a finished session
- **When** the member confirms deleting it
- **Then** the response is 204 and history, last-time and weekly figures exclude it; without confirmation nothing is deleted
- **Verification:** Backend: Automated · Web: Manual

### HIS-R02 · Weekly progress
- **Statement:** Progreso MUST show the completed sessions and the volume of the current Monday-to-Sunday week in the member's timezone, where volume is the sum of load times reps of completed sets and a session belongs to the week of its started_at.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/progress/service.py:27 · week_progress
  - fitos-web@fd31e13cfb3daf73e0c12253b8109a4e156a18b6 app/progress/WeekProgress.tsx:14 · WeekProgress


#### HIS-005 · The weekly figures count the week's sessions
- **Type:** Success
- **Priority:** High
- **Given** finished sessions this week and last week
- **When** the member reads the weekly progress
- **Then** only this week's sessions and volume are returned, with no target and no streak
- **Verification:** Backend: Automated


#### HIS-006 · Volume sums load times reps of completed sets
- **Type:** Success
- **Given** a session with 100 kg for 5 reps, 0 kg for 10 reps and a pending set
- **When** the member reads the weekly progress
- **Then** the session adds 500 kg of volume
- **Verification:** Backend: Automated


#### HIS-007 · Sunday 23:30 in Madrid stays in that week
- **Type:** Success
- **Priority:** High
- **Given** a session started at 23:30 on Sunday in Europe/Madrid
- **When** the member reads the weekly progress
- **Then** the session counts in that week and not in the next
- **Verification:** Backend: Automated


#### HIS-008 · A timezone change recalculates the week
- **Type:** Success
- **Given** the Sunday 23:30 Madrid session of the previous case
- **When** the member changes the timezone to Europe/Helsinki
- **Then** the session now counts in the following week
- **Verification:** Backend: Automated


#### HIS-009 · Deleting a session updates both weekly figures
- **Type:** Success
- **Priority:** High
- **Given** a session finished today
- **When** the member deletes it
- **Then** the weekly progress and today's sessions no longer include it
- **Verification:** Backend: Automated


#### HIS-010 · An empty week shows zeros
- **Type:** Success
- **Given** a member with no sessions this week
- **When** the member reads the weekly progress
- **Then** sessions and volume are 0
- **Verification:** Backend: Automated


#### HIS-011 · Today's sessions follow the local day
- **Type:** Success
- **Given** sessions near midnight in the member's timezone
- **When** the member reads today's sessions
- **Then** only those started on the member's current local day are listed
- **Verification:** Backend: Automated


#### HIS-012 · Progreso shows the weekly segment
- **Type:** Success
- **Given** a member with sessions this week
- **When** the member opens Progreso and selects Entreno
- **Then** the segment shows the sessions and the volume of the week, with the target as read-only context
- **Verification:** Web: Manual

## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.1.0 | v0.1.0 | Delivery | HIS-001, HIS-002, HIS-003, HIS-004, HIS-005, HIS-006, HIS-007, HIS-008, HIS-009, HIS-010, HIS-011, HIS-012, HIS-R01, HIS-R02 |
| v0.7.0 | v0.7.0 | Delivery | HIS-012 |
