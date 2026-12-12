# DEM — Demo data

## DEM

### DEM-R03 · Believable demo data
- **Delta:** modified
- **Statement:** The demo member MUST have, in Spanish, active and archived routines built from the reviewed exercise catalog, about twelve weeks of finished strength sessions at three per week whose dates are relative to the day the seed runs and whose weights progress, cardio sessions in the recent weeks, current week included when the day allows it, about twelve weeks of weight and waist measurements and a weekly session target that give a visible trend and training streak, a weight goal below the latest weight whose start is the first seeded weight, their own foods and recipes, a daily target and nutrition entries for the recent weeks computed with the same rules as the application. The seed MUST NOT create AI conversations.

#### DEM-013 · The demo member has a weight goal
- **Delta:** new
- **Requirement:** DEM-R03
- **Type:** Success
- **Given** an empty database
- **When** the seed runs and the body summary of the demo member is read, and the seed runs again
- **Then** the demo member has one goal below the latest weight whose start and date are the first seeded measurement, the summary shows it not reached with remaining kg and a progress between 0 and 1, and the second run changes nothing
- **Verification:** Backend: Automated
