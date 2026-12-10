# TRP — Training progress

## TRP

### TRP-R04 · Exercise progression and weekly volume
- **Delta:** modified
- **Statement:** The backend MUST provide, for the last 12 weeks, the top set and the volume per session of a chosen exercise and the sessions and volume of each week; the web MUST draw the progression as a line through its points in date order, together with the points, draw the weekly volume as bars, give each chart a text summary and a table alternative, and MUST hide a chart with fewer than two points behind an explanatory empty state.

#### TRP-021 · The progression is drawn as a line
- **Delta:** new
- **Requirement:** TRP-R04
- **Type:** Success
- **Given** a member with sessions of an exercise on three different dates, and another with a single session
- **When** each opens the progression of that exercise
- **Then** the first sees a line through the three points in date order together with the points, and the second sees the explanation instead of a chart
- **Verification:** Web: Automated
