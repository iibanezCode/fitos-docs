# BDY — Body measurements

## BDY

### BDY-R02 · Weight trend and summary
- **Delta:** modified
- **Statement:** The backend MUST compute the body summary over the last 90 days: a trend point only where at least three measurements fall in the 7 days ending that date, or else in the 14 days ending it, as their mean; no trend from fewer than three measurements; the change over the window as the last trend value minus the first; a waist chart only with at least three waist values; and a simple 14-day change for Hoy only with at least three measurements in those days. There MUST be no prediction, projected date, expected-progress band or composite score.

### BDY-R04 · Weight goal
- **Delta:** new
- **Statement:** A member MUST be able to set, change and remove one weight goal without history, from 20.0 to 500.0 kg with at most one decimal, only while they have at least one measurement. Setting a goal when there is none MUST store as its start the weight of the latest measurement and that date; changing it MUST keep the start; removing it and setting another MUST take a new start. The body summary MUST return the goal with the remaining kg, the progress from the start and whether it is reached, computed by the server from the last trend value or, without trend, the latest weight, for a loss and for a gain. Cuerpo MUST draw the goal as a dashed line labelled «Meta» on the weight chart with a meter of the progress and «Faltan N kg» or «Meta alcanzada», and offer a sheet to set, change and remove it in the member's unit; no member MUST reach another member's goal, and the goal MUST belong to the data of the member (included in the export of propose 15 and removed when the member's data is removed).

#### BDY-018 · A goal is set with the latest weight as its start
- **Delta:** new
- **Requirement:** BDY-R04
- **Type:** Success
- **Priority:** High
- **Given** a member whose latest measurement is 81.9 kg on 14 September and an older one of 82.4 kg, and another member
- **When** the member sets a goal of 77.0 kg and reads the body summary, and the other member reads theirs
- **Then** the response is 200 with weight_kg 77.0, start_kg 81.9 and set_on 14 September, the summary returns that goal with remaining_kg, progress and reached, and the other member's summary has goal null
- **Verification:** Backend: Automated

#### BDY-019 · An invalid goal is rejected
- **Delta:** new
- **Requirement:** BDY-R04
- **Type:** Failure
- **Given** a member with measurements and a member without any
- **When** the first sends a goal without weight, with 19.9 kg, with 500.1 kg and with 77.25 kg, and the second sends 77.0 kg
- **Then** the first gets 422 invalid_goal with the field weight_kg and the code required, range or decimals, the second gets 409 no_measurements, and nothing is saved
- **Verification:** Backend: Automated

#### BDY-020 · Changing the goal keeps its start
- **Delta:** new
- **Requirement:** BDY-R04
- **Type:** Success
- **Given** a goal of 77.0 kg with start 81.9 kg and a later measurement of 79.3 kg
- **When** the member changes the goal to 75.0 kg, edits the 81.9 kg measurement to 82.0 kg, then removes the goal and sets 76.0 kg
- **Then** after the change and the edit the start is still 81.9 kg with its date, and after removing and setting again the start is 79.3 kg with its date
- **Verification:** Backend: Automated

#### BDY-021 · A goal can be removed
- **Delta:** new
- **Requirement:** BDY-R04
- **Type:** Success
- **Given** a member with a goal and a member without one
- **When** each removes the goal and reads the body summary
- **Then** both get 204 and the summary has goal null
- **Verification:** Backend: Automated

#### BDY-022 · The server computes what remains for a loss and a gain
- **Delta:** new
- **Requirement:** BDY-R04
- **Type:** Success
- **Priority:** High
- **Given** a loss goal of 77.0 kg from 81.9 kg with a last trend value of 79.3 kg, a loss goal reached at 76.8 kg, a gain goal of 70.0 kg from 64.0 kg with only two measurements and a latest weight of 66.0 kg, and a goal equal to its start
- **When** the body summary is read for each
- **Then** the first returns remaining_kg 2.3, progress 0.53 and reached false, the second remaining_kg 0, progress 1 and reached true, the third uses the latest weight and returns remaining_kg 4.0, progress 0.33 and reached false, and the fourth returns reached true
- **Verification:** Backend: Automated

#### BDY-023 · The goal sheet sets, changes and removes the goal
- **Delta:** new
- **Requirement:** BDY-R04
- **Type:** Success
- **Priority:** High
- **Given** a member in Cuerpo with measurements and no goal, the same member with a goal, a member who shows lb, and a member without measurements
- **When** each looks for the goal and the first three open the sheet, type a value with a comma and save, change it or press Quitar meta
- **Then** «Fijar meta» opens a sheet with a decimal keypad and the latest weight as the future start, saving sends kg and shows the goal, changing it says the start is kept, Quitar meta removes it, the lb member types and reads lb while kg is sent, and the member without measurements is not offered a goal
- **Verification:** Web: Automated

#### BDY-024 · Cuerpo draws the goal and what remains
- **Delta:** new
- **Requirement:** BDY-R04
- **Type:** Success
- **Given** a member with a goal of 77.0 kg from 81.9 kg and 2.3 kg remaining, and a member who reached it
- **When** each opens Cuerpo
- **Then** the weight chart shows a dashed line labelled «Meta 77,0 kg» inside its range and the summary names the goal, the card shows «Faltan 2,3 kg», a meter at the progress and «Partida 81,9 kg» with its date, and the second sees «Meta alcanzada» with a full meter
- **Verification:** Web: Automated

#### BDY-017 · Cuerpo works at three widths
- **Delta:** modified
- **Requirement:** BDY-R03
- **Type:** Success
- **Given** a member with measurements and a goal, a member without a goal and a member without measurements
- **When** each opens Cuerpo at 1280, 768 and 390 px in light and dark
- **Then** from 1024 px the weight card sits in the first column and the waist and history in the second, below that one column, tables become stacked rows without horizontal scrolling, the goal sheet is a bottom sheet below 768 px, and nothing is clipped
- **Verification:** Web: Manual
