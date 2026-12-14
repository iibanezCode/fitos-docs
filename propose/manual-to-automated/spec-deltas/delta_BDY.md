# BDY

## BDY

### BDY-R04 · Weight goal
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** A member MUST be able to set, change and remove one weight goal without history, from 20.0 to 500.0 kg with at most one decimal, only while they have at least one measurement. Setting a goal when there is none MUST store as its start the weight of the latest measurement and that date; changing it MUST keep the start; removing it and setting another MUST take a new start. The body summary MUST return the goal with the remaining kg, the progress from the start and whether it is reached, computed by the server from the last trend value or, without trend, the latest weight, for a loss and for a gain. Cuerpo MUST draw the goal as a dashed line labelled «Meta» on the weight chart with a meter of the progress and «Faltan N kg» or «Meta alcanzada», and offer a sheet to set, change and remove it in the member's unit; no member MUST reach another member's goal, and the goal MUST belong to the data of the member (included in the export of propose 15 and removed when the member's data is removed).
- **Evidence** (internal): fitos-backend@524e15a04acb9aeb072c71ffea3174118465b85f app/progress/goal.py:71 · figures

#### BDY-016 · The add sheet is quick to fill
- **Delta:** modified
- **Requirement:** BDY-R03
- **Type:** Success
- **Given** a member in Cuerpo on a phone
- **When** the member opens the add action
- **Then** a bottom sheet opens with a numeric keypad for weight and waist, today as the date and no way to pick a future date
- **Verification:** Web: Automated

#### BDY-017 · Cuerpo works at three widths
- **Delta:** modified
- **Requirement:** BDY-R03
- **Type:** Success
- **Given** a member with measurements and a goal, a member without a goal and a member without measurements
- **When** each opens Cuerpo at 1280, 768 and 390 px in light and dark
- **Then** from 1024 px the weight card sits in the first column and the waist and history in the second, below that one column, tables become stacked rows without horizontal scrolling, the goal sheet is a bottom sheet below 768 px, and nothing is clipped
- **Verification:** Web: Automated
