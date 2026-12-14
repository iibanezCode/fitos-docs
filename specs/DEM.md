# DEM — Demo data

## 4. Functional requirements


### DEM-R01 · The demo seed is explicitly allowed
- **Statement:** The demo seed MUST refuse to run, change nothing and exit with a nonzero status unless the environment variable FITOS_ALLOW_DEMO_SEED is true, so that it never runs by accident outside development and demonstrations.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/seed_demo.py:40 · allowed
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/seed_demo.py:278 · main



#### DEM-001 · The seed refuses to run unless allowed
- **Type:** Failure
- **Priority:** High
- **Given** a database with one ordinary member and FITOS_ALLOW_DEMO_SEED unset, empty or any value other than true
- **When** the seed is run, with and without --reset
- **Then** it exits with a nonzero status and a message naming the variable, and no member, routine, session or nutrition row is created, changed or deleted
- **Verification:** Backend: Automated


#### DEM-002 · The seed runs when explicitly allowed
- **Type:** Success
- **Given** an empty database migrated to head and FITOS_ALLOW_DEMO_SEED set to true
- **When** the seed is run
- **Then** it exits with status zero and the demo member exists
- **Verification:** Backend: Automated

### DEM-R02 · The demo member
- **Statement:** The demo seed MUST create one member with the email demo@demo.fitos.local, a verified email, a display name and a fixed password of at least 12 characters documented in the infra README, hashed like any other password, so that signing in lands on Hoy without onboarding. Every demo member MUST use the domain demo.fitos.local.
- **Evidence** (internal): fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/seed_demo.py:44 · seed_member



#### DEM-003 · The demo member can sign in
- **Type:** Success
- **Priority:** High
- **Given** a seeded database
- **When** a client signs in with demo@demo.fitos.local and the documented password and asks who it is
- **Then** the sign-in succeeds, the member is reported as onboarded with a display name, and the stored password is a hash, not the password
- **Verification:** Backend: Automated

### DEM-R03 · Believable demo data
- **Statement:** The demo member MUST have, in Spanish, active and archived routines built from the reviewed exercise catalog, about twelve weeks of finished strength sessions at three per week whose dates are relative to the day the seed runs and whose weights progress, cardio sessions in the recent weeks, current week included when the day allows it, about twelve weeks of weight and waist measurements and a weekly session target that give a visible trend and training streak, a weight goal below the latest weight whose start is the first seeded weight, their own foods and recipes, a daily target and nutrition entries for the recent weeks computed with the same rules as the application. The seed MUST NOT create AI conversations.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/seed_demo.py:93 · seed_routines
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/seed_demo.py:111 · seed_history
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/seed_demo.py:176 · seed_nutrition

#### DEM-004 · The demo member has routines in every state
- **Type:** Success
- **Given** a seeded database
- **When** the demo member lists their routines and asks for the archived ones
- **Then** there are three active routines and one archived routine, each with at least four ordered exercises from the catalog with target sets and reps, and every name and note is in Spanish
- **Verification:** Backend: Automated


#### DEM-005 · The demo member has twelve weeks of finished sessions
- **Type:** Success
- **Given** a seeded database on a known day
- **When** the demo member reads their history and progress
- **Then** each of the 12 complete Monday-to-Sunday weeks before the current week holds exactly 3 finished strength sessions, on its Monday, Wednesday and Friday, 36 in all, the current week holds the strength sessions of those weekdays that fall before that day and none dated that day or later, the weights for the main lift of each routine are higher in the last complete week than in the first, and the same seed on the same day produces the same sessions
- **Verification:** Backend: Automated

#### DEM-006 · The demo member has a target, foods, recipes and logged days
- **Type:** Success
- **Given** a seeded database on a known day
- **When** the demo member reads their foods, recipes, target and the day summaries of the last 28 days
- **Then** there are at least ten foods and two recipes whose ingredients are the member's own foods, one target with its macros in effect for the whole period, every one of the 28 days has entries in at least three meals and includes a recipe on some days, and each entry carries the values the application's own calculation gives
- **Verification:** Backend: Automated


#### DEM-010 · The demo member has measurements and a streak
- **Type:** Success
- **Given** a seeded database on a known day
- **When** the demo member reads the body summary and the training progress
- **Then** there are at least 30 measurements in the last 90 days with a waist on at least 10 of them, the trend exists and the waist chart is available, the target is 3 and the current streak is at least 4 weeks
- **Verification:** Backend: Automated


#### DEM-011 · The demo member has cardio sessions in the recent weeks
- **Type:** Success
- **Priority:** High
- **Given** a seeded database on Friday 11 December 2026 at 12:00 in Europe/Madrid
- **When** the demo member reads their history, today's sessions and the cardio progress
- **Then** there are cardio sessions on the Tuesday of each of the last six complete weeks, on the Saturday of each of the last three, on Tuesday 8 December and today at 07:00, 11 in all, with Correr, Caminar and Bicicleta with distance, an Elíptica session with no distance and a session with two entries, every value inside the limits, the current week shows a cardio session in the cardio progress and in today's sessions, and the strength sessions and the streak of DEM-005 and DEM-010 are unchanged
- **Verification:** Backend: Automated


#### DEM-013 · The demo member has a weight goal
- **Type:** Success
- **Given** an empty database
- **When** the seed runs and the body summary of the demo member is read, and the seed runs again
- **Then** the demo member has one goal below the latest weight whose start and date are the first seeded measurement, the summary shows it not reached with remaining kg and a progress between 0 and 1, and the second run changes nothing
- **Verification:** Backend: Automated

### DEM-R04 · Safe to repeat and to reset
- **Statement:** Running the seed again on the same day MUST NOT duplicate data or fail. Running it with --reset MUST remove only the members with the domain demo.fitos.local and everything they own before seeding again, and MUST leave every other member and the exercise catalog untouched.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/seed_demo.py:228 · seed
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/seed_demo.py:241 · reset



#### DEM-007 · Running the seed twice changes nothing
- **Type:** Success
- **Given** a seeded database
- **When** the seed is run again on the same day without --reset
- **Then** it exits with status zero and the number of rows of every demo table, and the demo member's id, are the same as after the first run
- **Verification:** Backend: Automated


#### DEM-008 · Reset removes only the demo data
- **Type:** Success
- **Priority:** High
- **Given** a seeded database that also has an ordinary member with routines, sessions and nutrition data
- **When** the seed is run with --reset
- **Then** the demo member is recreated with its full data and the ordinary member, their data and the exercise catalog have exactly the same rows as before
- **Verification:** Backend: Automated


#### DEM-012 · Reset removes the cardio data of the demo member only
- **Type:** Success
- **Priority:** High
- **Given** a seeded database where an ordinary member also has a cardio session and a cardio routine
- **When** the seed is run with --reset and the tables with a member are checked
- **Then** the demo cardio sessions and entries are recreated with no leftovers of the old ones, no table that holds data of the demo member keeps rows of the old demo member, and the ordinary member's cardio session and routine are unchanged
- **Verification:** Backend: Automated

### DEM-R05 · Seeding the running stack
- **Statement:** The infra repository MUST provide a script that seeds the running stack through the backend container with the permission variable set for that run only, and its README MUST document the script, the reset option and the demo credentials.
- **Evidence** (internal):
  - fitos-infra@c2e837e642d18ec599cade71e1bc844695bf4080 scripts/seed-demo.sh:22 · seed-demo.sh
  - fitos-infra@c2e837e642d18ec599cade71e1bc844695bf4080 README.md:40 · Demo


#### DEM-009 · The script seeds the running stack
- **Type:** Success
- **Given** the stack is running from the infra repository and the README documents the script
- **When** the person runs the script, then signs in on the web with the documented credentials and opens Hoy, Entreno, Progreso and Nutrición
- **Then** the script succeeds without the permission variable being set in the stack's environment, and the four tabs show routines, history, progress and nutrition data for the demo member
- **Verification:** Infra: Manual


## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.6.0 | v0.6.0 | Delivery | DEM-001, DEM-002, DEM-003, DEM-004, DEM-005, DEM-006, DEM-007, DEM-008, DEM-009, DEM-R01, DEM-R02, DEM-R03, DEM-R04, DEM-R05 |
| v0.7.0 | v0.7.0 | Delivery | DEM-005, DEM-010, DEM-R03 |
| v0.9.0 | v0.9.0 | Delivery | DEM-005, DEM-011, DEM-012, DEM-R03 |
| v0.9.2 | v0.9.2 | Delivery | DEM-012 |
| v0.10.0 | v0.10.0 | Delivery | DEM-013, DEM-R03 |
