# DEM — Demo data

## DEM

### DEM-R03 · Believable demo data
- **Delta:** modified
- **Statement:** The demo member MUST have, in Spanish, active and archived routines built from the reviewed exercise catalog, about twelve weeks of finished strength sessions at three per week whose dates are relative to the day the seed runs and whose weights progress, cardio sessions in the recent weeks, current week included when the day allows it, about twelve weeks of weight and waist measurements and a weekly session target that give a visible trend and training streak, their own foods and recipes, a daily target and nutrition entries for the recent weeks computed with the same rules as the application. The seed MUST NOT create AI conversations.

#### DEM-005 · The demo member has twelve weeks of finished sessions
- **Delta:** modified
- **Requirement:** DEM-R03
- **Type:** Success
- **Given** a seeded database on a known day
- **When** the demo member reads their history and progress
- **Then** each of the 12 complete Monday-to-Sunday weeks before the current week holds exactly 3 finished strength sessions, on its Monday, Wednesday and Friday, 36 in all, the current week holds the strength sessions of those weekdays that fall before that day and none dated that day or later, the weights for the main lift of each routine are higher in the last complete week than in the first, and the same seed on the same day produces the same sessions
- **Verification:** Backend: Automated

#### DEM-011 · The demo member has cardio sessions in the recent weeks
- **Delta:** new
- **Requirement:** DEM-R03
- **Type:** Success
- **Priority:** High
- **Given** a seeded database on Friday 11 December 2026 at 12:00 in Europe/Madrid
- **When** the demo member reads their history, today's sessions and the cardio progress
- **Then** there are cardio sessions on the Tuesday of each of the last six complete weeks, on the Saturday of each of the last three, on Tuesday 8 December and today at 07:00, 11 in all, with Correr, Caminar and Bicicleta with distance, an Elíptica session with no distance and a session with two entries, every value inside the limits, the current week shows a cardio session in the cardio progress and in today's sessions, and the strength sessions and the streak of DEM-005 and DEM-010 are unchanged
- **Verification:** Backend: Automated

#### DEM-012 · Reset removes the cardio data of the demo member only
- **Delta:** new
- **Requirement:** DEM-R04
- **Type:** Success
- **Priority:** High
- **Given** a seeded database where an ordinary member also has a cardio session and a cardio routine
- **When** the seed is run with --reset and the tables with a member are checked
- **Then** the demo cardio sessions, entries and routines are recreated with no leftovers of the old ones, no table that holds data of the demo member keeps rows of the old demo member, and the ordinary member's cardio session and routine are unchanged
- **Verification:** Backend: Automated
