# DEM — Demo data

## DEM

#### DEM-012 · Reset removes the cardio data of the demo member only
- **Delta:** modified
- **Requirement:** DEM-R04
- **Reason:** The seed creates cardio sessions only; the cardio routine belongs to the ordinary member of the test.
- **Type:** Success
- **Priority:** High
- **Given** a seeded database where an ordinary member also has a cardio session and a cardio routine
- **When** the seed is run with --reset and the tables with a member are checked
- **Then** the demo cardio sessions and entries are recreated with no leftovers of the old ones, no table that holds data of the demo member keeps rows of the old demo member, and the ordinary member's cardio session and routine are unchanged
- **Verification:** Backend: Automated
