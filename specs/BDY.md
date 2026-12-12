# BDY — Body measurements

## 4. Functional requirements


### BDY-R01 · Body measurements
- **Statement:** The member MUST be able to add, edit and delete their own measurements, each with a required weight from 20.0 to 500.0 kg with at most one decimal, an optional waist from 30.0 to 300.0 cm with at most one decimal and an optional note of at most 200 characters, one measurement per date and none after today in the member's timezone; the latest measurement MUST be the one with the most recent date; no member MUST reach another member's measurements; the web MUST ask for confirmation before deleting and MUST show weights in the member's unit while the backend stores kg.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/progress/measurements.py:47 · parse
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/progress/measurements.py:125 · create
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/progress/MeasurementSheet.tsx:20 · MeasurementSheet
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/progress/ConfirmMeasurementDelete.tsx:6 · ConfirmMeasurementDelete



#### BDY-001 · A measurement is saved
- **Type:** Success
- **Priority:** High
- **Given** a member with no measurements
- **When** the member saves 78.4 kg, a waist of 84.0 cm and the note «en ayunas» for a date this week
- **Then** the response is 201 with those values and the measurement is listed newest date first
- **Verification:** Backend: Automated


#### BDY-002 · A date holds one measurement
- **Type:** Failure
- **Given** a measurement of 78.4 kg on a date
- **When** the member saves another measurement for the same date
- **Then** the response is 409 measurement_exists with the id of the first one and the first one is unchanged
- **Verification:** Backend: Automated


#### BDY-003 · An invalid measurement is rejected
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves a measurement without weight, with 19.9 kg, with 500.1 kg, with 78.45 kg, with a waist of 29.9 cm, with a note of 201 characters or dated tomorrow in the member's timezone
- **Then** the response is 422 invalid_measurement with each offending field and its code required, range, decimals, too_long or future_date and nothing is saved
- **Verification:** Backend: Automated


#### BDY-004 · A measurement can be edited
- **Type:** Success
- **Given** measurements of 78.4 kg two days ago and 78.0 kg yesterday
- **When** the member changes the first to 78.6 kg and moves it to three days ago, then tries to move it to yesterday
- **Then** the first change answers 200 with the new values and the move onto yesterday answers 409 measurement_exists and changes nothing
- **Verification:** Backend: Automated


#### BDY-005 · A measurement can be deleted after confirming
- **Type:** Success
- **Priority:** High
- **Given** a measurement and the Cuerpo history open
- **When** the member asks to delete it and then confirms
- **Then** without confirmation nothing is deleted, after confirmation the response is 204, the measurement leaves the history, the chart and the summary, and deleting it again answers 404
- **Verification:** Backend: Automated · Web: Automated


#### BDY-006 · Another member's measurements are unreachable
- **Type:** Failure
- **Given** a measurement of one member
- **When** another member edits or deletes it by its id
- **Then** the response is 404 and the measurement is unchanged
- **Verification:** Backend: Automated


#### BDY-007 · The latest measurement is the most recent date
- **Type:** Success
- **Given** a measurement dated yesterday saved first and one dated three days ago saved afterwards
- **When** the member reads the body summary
- **Then** the latest measurement is the one dated yesterday
- **Verification:** Backend: Automated


#### BDY-012 · Weights follow the member's unit
- **Type:** Success
- **Given** a member who shows weights in lb and a stored measurement of 78.4 kg
- **When** the member opens Cuerpo and saves 172.8 lb for a new date
- **Then** the stored one reads 172,8 lb, the new one is sent as 78.4 kg and the waist keeps showing in cm
- **Verification:** Web: Automated

### BDY-R02 · Weight trend and summary
- **Statement:** The backend MUST compute the body summary over the last 90 days: a trend point only where at least three measurements fall in the 7 days ending that date, or else in the 14 days ending it, as their mean; no trend from fewer than three measurements; the change over the window as the last trend value minus the first; a waist chart only with at least three waist values; and a simple 14-day change for Hoy only with at least three measurements in those days. There MUST be no weight goal, prediction or composite score.
- **Evidence** (internal): fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/progress/body.py:22 · body_summary



#### BDY-008 · The trend appears at the third measurement
- **Type:** Success
- **Priority:** High
- **Given** measurements of 80.0, 79.0, 78.0, 77.0 and 76.0 kg on five consecutive days ending today
- **When** the member reads the body summary after the first two, and then after all five
- **Then** with two measurements the trend is null, and with five the trend holds 79.0 on the third day, 78.5 on the fourth and 78.0 today, the window is 7 days and the change is -1.0 kg
- **Verification:** Backend: Automated


#### BDY-009 · The trend falls back to 14 days
- **Type:** Success
- **Given** measurements of 80.0 kg 12 days ago, 79.0 kg 9 days ago and 78.0 kg 2 days ago
- **When** the member reads the body summary
- **Then** the trend holds one point of 79.0 kg dated 2 days ago because only the 14-day window reaches three measurements, the trend window is 14 days and the change is null
- **Verification:** Backend: Automated


#### BDY-010 · Hoy gets a simple 14-day change
- **Type:** Success
- **Given** measurements of 82.0 kg 20 days ago, 81.0 kg 13 days ago, 80.0 kg 7 days ago and 79.0 kg today, and later a member whose last 14 days hold only two measurements
- **When** each member reads the body summary
- **Then** the first one has a 14-day change of -2.0 kg from the earliest measurement inside those days and the second one has none
- **Verification:** Backend: Automated


#### BDY-011 · The waist chart needs three values
- **Type:** Success
- **Given** a member with two measurements that include a waist and a third without
- **When** the member reads the body summary, and again after adding a waist to the third
- **Then** the waist chart is false at first and true afterwards
- **Verification:** Backend: Automated

### BDY-R03 · Cuerpo in Progreso
- **Statement:** Progreso MUST offer the segments Cuerpo and Entreno with Cuerpo selected by default and addressable by URL; Cuerpo MUST show the latest weight and its change, the weight chart with its trend or «Sin tendencia todavía», the waist chart when available, the measurement history and an add-measurement sheet with a numeric keypad, and MUST show «Registra tu primer peso» when there are no measurements; every chart MUST have a text summary and a table alternative and the screen MUST work at 390, 768 and 1280 px in both themes.
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/progress/ProgressSegments.tsx:3 · ProgressSegments
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/progress/Body.tsx:21 · Body


#### BDY-013 · Progreso offers Cuerpo and Entreno
- **Type:** Success
- **Given** a signed-in member
- **When** the member opens Progreso, then selects Entreno and reloads the page
- **Then** Cuerpo is selected first, the segment is part of the URL and reloading keeps Entreno
- **Verification:** Web: Automated


#### BDY-014 · Cuerpo without measurements invites the first weight
- **Type:** Success
- **Given** a member with no measurements
- **When** the member opens Cuerpo
- **Then** the screen shows «Registra tu primer peso» with the add action and no hero or chart
- **Verification:** Web: Automated


#### BDY-015 · Cuerpo shows the figures, the charts and the history
- **Type:** Success
- **Priority:** High
- **Given** a member with measurements over several weeks, some of them with waist
- **When** the member opens Cuerpo
- **Then** the hero shows the latest weight and its change, the weight chart shows the points and the trend with a text summary and a table, the waist chart appears with three waist values, and the history lists date, weight, waist and note with edit and delete
- **Verification:** Web: Automated

#### BDY-016 · The add sheet is quick to fill
- **Type:** Success
- **Given** a member in Cuerpo on a phone
- **When** the member opens the add action
- **Then** a bottom sheet opens with a numeric keypad for weight and waist, today as the date and no way to pick a future date
- **Verification:** Web: Manual


#### BDY-017 · Cuerpo works at three widths
- **Type:** Success
- **Given** a member with and a member without measurements
- **When** each opens Cuerpo at 1280, 768 and 390 px in light and dark
- **Then** the layout follows the shell patterns, tables become stacked rows without horizontal scrolling and nothing is clipped
- **Verification:** Web: Manual


## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.7.0 | v0.7.0 | Delivery | BDY-001, BDY-002, BDY-003, BDY-004, BDY-005, BDY-006, BDY-007, BDY-008, BDY-009, BDY-010, BDY-011, BDY-012, BDY-013, BDY-014, BDY-015, BDY-016, BDY-017, BDY-R01, BDY-R02, BDY-R03 |
| v0.9.2 | v0.9.2 | Delivery | BDY-015 |
