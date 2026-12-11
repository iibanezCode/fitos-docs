# HIS — History and progress

## HIS

### HIS-R03 · Cardio in History and in the weekly figures
- **Delta:** new
- **Statement:** History MUST list cardio sessions with strength sessions, a cardio row showing its type, duration and, only when there is distance, the distance and the average pace instead of sets and volume, and its detail MUST list its entries; a cardio session MUST count as a session in the weekly figures and today's sessions and MUST add no volume; deleting it MUST need the same confirmation as any session and remove it from every figure.

#### HIS-013 · History lists cardio and strength sessions together
- **Delta:** new
- **Requirement:** HIS-R03
- **Type:** Success
- **Priority:** High
- **Given** a strength session Torso A with 12 sets and 3600 kg and a cardio session Cardio 11 dic of 1800 s with 5 km, the cardio one newer
- **When** the member lists History
- **Then** both are listed newest first, the cardio item has kind cardio, duration 1800, sets null, volume null, distance 5.00 and pace 360, and the strength item has kind strength, distance null and pace null
- **Verification:** Backend: Automated

#### HIS-014 · The detail of a cardio session lists its entries
- **Delta:** new
- **Requirement:** HIS-R03
- **Type:** Success
- **Given** a cardio session with Correr 1500 s and 5 km at 150 ppm and Caminar 600 s with no distance and a note
- **When** the member opens its detail
- **Then** the detail has kind cardio, no exercises, two entries in order with their durations, distances, heart rate, notes and paces, and sets and volume null
- **Verification:** Backend: Automated

#### HIS-015 · A mixed week counts both kinds of session
- **Delta:** new
- **Requirement:** HIS-R03
- **Type:** Success
- **Priority:** High
- **Given** this week two strength sessions with volumes of 1000 kg and 800 kg and one cardio session of 30 minutes
- **When** the member reads the weekly progress
- **Then** the week has 3 sessions and a volume of 1800 kg, and the cardio session adds nothing to the volume
- **Verification:** Backend: Automated

#### HIS-016 · Today lists a cardio session like any other
- **Delta:** new
- **Requirement:** HIS-R03
- **Type:** Success
- **Given** a strength session at 08:00 and a cardio session of 1800 s with 5 km at 18:00 today, and one cardio session yesterday
- **When** the member reads today's sessions
- **Then** the list holds the two sessions of today ordered by start with kind, duration and distance, null distance for the strength one, and not the one of yesterday
- **Verification:** Backend: Automated

#### HIS-017 · Deleting a cardio session removes its figures
- **Delta:** new
- **Requirement:** HIS-R03
- **Type:** Success
- **Given** a cardio session finished today of 1800 s and 5 km and a strength session today
- **When** the member deletes the cardio session
- **Then** the response is 204, the session is not found any more and the week and today's sessions count only the strength session
- **Verification:** Backend: Automated

#### HIS-018 · The cardio row shows duration, distance and pace
- **Delta:** new
- **Requirement:** HIS-R03
- **Type:** Success
- **Priority:** High
- **Given** History with a strength session and the cardio session Cardio 11 dic of 32 minutes with 5,00 km
- **When** the member opens History on 390 and 1280 px
- **Then** the cardio row shows the name, the type «Cardio», «32 min», «5,00 km» and «6:24 min/km» and no sets or volume, the strength row is unchanged and both are grouped by week
- **Verification:** Web: Automated

#### HIS-019 · A cardio row without distance shows only the duration
- **Delta:** new
- **Requirement:** HIS-R03
- **Type:** Success
- **Given** History with a cardio session of 45 minutes on the elliptical with no distance
- **When** the member opens History
- **Then** the row shows the type and «45 min» and no distance, no pace and no zero, and the detail says «Sin distancia»
- **Verification:** Web: Automated

#### HIS-020 · The detail of a cardio session shows its entries
- **Delta:** new
- **Requirement:** HIS-R03
- **Type:** Success
- **Given** a cardio session with two entries
- **When** the member opens its detail
- **Then** the detail shows the name, the date, the total duration, distance and pace and each entry with its activity, duration, distance, pace, heart rate and notes, with «Sin registro» for what is missing
- **Verification:** Web: Automated

#### HIS-021 · Deleting a cardio session asks for confirmation
- **Delta:** new
- **Requirement:** HIS-R03
- **Type:** Success
- **Given** the detail of a cardio session
- **When** the member chooses Eliminar
- **Then** a confirmation states that the session will disappear from History and from the weekly figures as for any session and only after confirming is it deleted
- **Verification:** Web: Automated

#### HIS-022 · The cardio history screens work at three widths
- **Delta:** new
- **Requirement:** HIS-R03
- **Type:** Success
- **Given** a member with cardio sessions
- **When** the member opens History and a cardio detail at 1280, 768 and 390 px in light and dark and at 200% zoom
- **Then** the rows and the detail follow the shell patterns and nothing is clipped
- **Verification:** Web: Manual

### HIS-R01 · Session history
- **Delta:** modified
- **Statement:** History MUST list finished sessions of both kinds newest first, show the detail of the member's own sessions, and delete a session after confirmation so that it no longer counts; a strength row shows routine, duration, sets and volume and a cardio row shows duration and, when there is distance, distance and pace.

### HIS-R02 · Weekly progress
- **Delta:** modified
- **Statement:** Progreso MUST show the completed sessions, strength and cardio, and the volume of the strength sessions of the current Monday-to-Sunday week in the member's timezone, where volume is the sum of load times reps of completed sets, a cardio session adds no volume and a session belongs to the week of its started_at.
