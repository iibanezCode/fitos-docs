# HIS — History and progress

## 4. Functional requirements


### HIS-R01 · Session history
- **Statement:** History MUST list finished sessions of both kinds newest first, show the detail of the member's own sessions, and delete a session after confirmation so that it no longer counts; a strength row shows routine, duration, sets and volume and a cardio row shows duration and, when there is distance, distance and pace.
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
- **Statement:** Progreso MUST show the completed sessions, strength and cardio, and the volume of the strength sessions of the current Monday-to-Sunday week in the member's timezone, where volume is the sum of load times reps of completed sets, a cardio session adds no volume and a session belongs to the week of its started_at.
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


### HIS-R03 · Cardio in History and in the weekly figures
- **Statement:** History MUST list cardio sessions with strength sessions, a cardio row showing its type, duration and, only when there is distance, the distance and the average pace instead of sets and volume, and its detail MUST list its entries; a cardio session MUST count as a session in the weekly figures and today's sessions and MUST add no volume; deleting it MUST need the same confirmation as any session and remove it from every figure.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/history/service.py:59 · item
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/history/service.py:99 · session_payload
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/history/SessionHistory.tsx:10 · SessionHistory


#### HIS-013 · History lists cardio and strength sessions together
- **Type:** Success
- **Priority:** High
- **Given** a strength session Torso A with 12 sets and 3600 kg and a cardio session Cardio 11 dic of 1800 s with 5 km, the cardio one newer
- **When** the member lists History
- **Then** both are listed newest first, the cardio item has kind cardio, duration 1800, sets null, volume null, distance 5.00 and pace 360, and the strength item has kind strength, distance null and pace null
- **Verification:** Backend: Automated


#### HIS-014 · The detail of a cardio session lists its entries
- **Type:** Success
- **Given** a cardio session with Correr 1500 s and 5 km at 150 ppm and Caminar 600 s with no distance and a note
- **When** the member opens its detail
- **Then** the detail has kind cardio, no exercises, two entries in order with their durations, distances, heart rate, notes and paces, and sets and volume null
- **Verification:** Backend: Automated


#### HIS-015 · A mixed week counts both kinds of session
- **Type:** Success
- **Priority:** High
- **Given** this week two strength sessions with volumes of 1000 kg and 800 kg and one cardio session of 30 minutes
- **When** the member reads the weekly progress
- **Then** the week has 3 sessions and a volume of 1800 kg, and the cardio session adds nothing to the volume
- **Verification:** Backend: Automated


#### HIS-016 · Today lists a cardio session like any other
- **Type:** Success
- **Given** a strength session at 08:00 and a cardio session of 1800 s with 5 km at 18:00 today, and one cardio session yesterday
- **When** the member reads today's sessions
- **Then** the list holds the two sessions of today ordered by start with kind, duration and distance, null distance for the strength one, and not the one of yesterday
- **Verification:** Backend: Automated


#### HIS-017 · Deleting a cardio session removes its figures
- **Type:** Success
- **Given** a cardio session finished today of 1800 s and 5 km and a strength session today
- **When** the member deletes the cardio session
- **Then** the response is 204, the session is not found any more and the week and today's sessions count only the strength session
- **Verification:** Backend: Automated


#### HIS-018 · The cardio row shows duration, distance and pace
- **Type:** Success
- **Priority:** High
- **Given** History with a strength session and the cardio session Cardio 11 dic of 32 minutes with 5,00 km
- **When** the member opens History on 390 and 1280 px
- **Then** the cardio row shows the name, the type «Cardio», «32 min», «5,00 km» and «6:24 min/km» and no sets or volume, the strength row is unchanged and both are grouped by week
- **Verification:** Web: Automated


#### HIS-019 · A cardio row without distance shows only the duration
- **Type:** Success
- **Given** History with a cardio session of 45 minutes on the elliptical with no distance
- **When** the member opens History
- **Then** the row shows the type and «45 min» and no distance, no pace and no zero, and the detail says «Sin distancia»
- **Verification:** Web: Automated


#### HIS-020 · The detail of a cardio session shows its entries
- **Type:** Success
- **Given** a cardio session with two entries
- **When** the member opens its detail
- **Then** the detail shows the name, the date, the total duration, distance and pace and each entry with its activity, duration, distance, pace, heart rate and notes, with «Sin registro» for what is missing
- **Verification:** Web: Automated


#### HIS-021 · Deleting a cardio session asks for confirmation
- **Type:** Success
- **Given** the detail of a cardio session
- **When** the member chooses Eliminar
- **Then** a confirmation states that the session will disappear from History and from the weekly figures as for any session and only after confirming is it deleted
- **Verification:** Web: Automated


#### HIS-022 · The cardio history screens work at three widths
- **Type:** Success
- **Given** a member with cardio sessions
- **When** the member opens History and a cardio detail at 1280, 768 and 390 px in light and dark and at 200% zoom
- **Then** the rows and the detail follow the shell patterns and nothing is clipped
- **Verification:** Web: Manual

## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.1.0 | v0.1.0 | Delivery | HIS-001, HIS-002, HIS-003, HIS-004, HIS-005, HIS-006, HIS-007, HIS-008, HIS-009, HIS-010, HIS-011, HIS-012, HIS-R01, HIS-R02 |
| v0.7.0 | v0.7.0 | Delivery | HIS-012 |
| v0.9.0 | v0.9.0 | Delivery | HIS-013, HIS-014, HIS-015, HIS-016, HIS-017, HIS-018, HIS-019, HIS-020, HIS-021, HIS-022, HIS-R01, HIS-R02, HIS-R03 |
