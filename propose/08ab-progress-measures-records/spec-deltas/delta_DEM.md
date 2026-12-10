# DEM — Demo data

## DEM

### DEM-R03 · Believable demo data
- **Delta:** modified
- **Statement:** The demo member MUST have, in Spanish, active and archived routines built from the reviewed exercise catalog, about twelve weeks of finished sessions at three per week whose dates are relative to the day the seed runs and whose weights progress, about twelve weeks of weight and waist measurements and a weekly session target that give a visible trend and training streak, their own foods and recipes, a daily target and nutrition entries for the recent weeks computed with the same rules as the application. The seed MUST NOT create AI conversations.

#### DEM-005 · The demo member has twelve weeks of finished sessions
- **Delta:** modified
- **Requirement:** DEM-R03
- **Type:** Success
- **Given** a seeded database on a known day
- **When** the demo member reads their history and progress
- **Then** each of the 12 complete Monday-to-Sunday weeks before the current week holds exactly 3 finished sessions, on its Monday, Wednesday and Friday, 36 in all, the current week holds the sessions of those weekdays that fall before that day and none dated that day or later, the weights for the main lift of each routine are higher in the last complete week than in the first, and the same seed on the same day produces the same sessions
- **Verification:** Backend: Automated

#### DEM-010 · The demo member has measurements and a streak
- **Delta:** new
- **Requirement:** DEM-R03
- **Type:** Success
- **Given** a seeded database on a known day
- **When** the demo member reads the body summary and the training progress
- **Then** there are at least 30 measurements in the last 90 days with a waist on at least 10 of them, the trend exists and the waist chart is available, the target is 3 and the current streak is at least 4 weeks
- **Verification:** Backend: Automated
