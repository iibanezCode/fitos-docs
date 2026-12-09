# TGT — Targets

## TGT

### TGT-R01 · Daily target
- **Delta:** new
- **Statement:** The member MUST be able to set a manual daily target of kcal, protein, carbohydrates and fat with optional fiber, effective from today, with a warning that never blocks saving when kcal differ more than 20 % from 4 kcal per gram of protein and carbohydrates and 9 per gram of fat, and the app MUST never invent a target, and no member MUST reach another member's targets.

#### TGT-001 · A target is set from today
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a member without a target
- **When** the member sets 2400 kcal, 160 g protein, 240 g carbohydrates and 80 g fat
- **Then** the response is 200 with the target effective from today in the member's timezone and reading the target returns it
- **Verification:** Backend: Automated


#### TGT-002 · A target needs positive kcal and non-negative macros
- **Delta:** new
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves a target with zero kcal or a negative macro
- **Then** the response is 422 with the offending fields, the target is unchanged and the form shows the error
- **Verification:** Backend: Automated · Web: Automated


#### TGT-003 · An incoherent target warns but saves
- **Delta:** new
- **Type:** Success
- **Given** a signed-in member
- **When** the member sets 2000 kcal with 100 g protein, 100 g carbohydrates and 20 g fat
- **Then** the target is saved with a coherence warning, the web shows the warning and neither blocks nor corrects the values
- **Verification:** Backend: Automated · Web: Automated


#### TGT-004 · A member without a target has none
- **Delta:** new
- **Type:** Success
- **Given** a member who never set a target
- **When** the member reads the target and the day
- **Then** both return no target and no remaining, never zero values
- **Verification:** Backend: Automated


#### TGT-005 · Targets belong to their member
- **Delta:** new
- **Type:** Failure
- **Given** two members with different targets and a visitor without a session
- **When** each member reads the target and the history, and the visitor calls any target route
- **Then** each member sees only their own and the visitor gets 401
- **Verification:** Backend: Automated


### TGT-R02 · Target history
- **Delta:** new
- **Statement:** A new target MUST take effect from today and end the previous one, a target set again on the same day MUST replace it, past days MUST keep the target they had, and the history MUST list the targets newest first.

#### TGT-006 · A new target ends the previous one
- **Delta:** new
- **Type:** Success
- **Given** a target active since 1 December
- **When** the member sets another on 9 December
- **Then** the first ends on 8 December and the second is active from 9 December
- **Verification:** Backend: Automated


#### TGT-007 · A target set twice on the same day is replaced
- **Delta:** new
- **Type:** Success
- **Given** a target set today
- **When** the member sets another today
- **Then** only one target exists for today with the latest values
- **Verification:** Backend: Automated


#### TGT-008 · Past days keep the target they had
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a target of 2400 kcal until 8 December and one of 2200 kcal from 9 December
- **When** the member reads the day of 5 December and the day of 9 December
- **Then** the first shows 2400 and the second 2200, and a day before the first target shows no target
- **Verification:** Backend: Automated


#### TGT-009 · The history lists targets newest first
- **Delta:** new
- **Type:** Success
- **Given** three targets set on different days
- **When** the member reads the history
- **Then** they are returned newest first with their effective dates and the active one has no end
- **Verification:** Backend: Automated


#### TGT-010 · A future day shows the target active today
- **Delta:** new
- **Type:** Success
- **Given** an active target of 2400 kcal
- **When** the member reads a day after today
- **Then** the day is read-only and shows that target
- **Verification:** Backend: Automated


### TGT-R03 · Remaining in Día
- **Delta:** new
- **Statement:** Día MUST show consumed against the target of the day and the remaining for kcal and each macro, stating an exceeded target neutrally, and without a target MUST show the consumed values with a discreet Definir objetivo link.

#### TGT-011 · The day returns the remaining against its target
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a target of 2400 kcal and entries adding up to 1680 kcal
- **When** the member reads the day
- **Then** the remaining is 720 kcal and each macro is the target minus the consumed value
- **Verification:** Backend: Automated


#### TGT-012 · An exceeded target is stated neutrally
- **Delta:** new
- **Type:** Success
- **Given** a target of 2000 kcal and 2130 kcal consumed
- **When** the member reads the day
- **Then** the API returns a remaining of minus 130 kcal and the web says 130 kcal por encima with no error styling
- **Verification:** Backend: Automated · Web: Automated


#### TGT-013 · An empty day with a target shows the full target
- **Delta:** new
- **Type:** Success
- **Given** a target of 2400 kcal and a day without entries
- **When** the member reads the day
- **Then** the totals are absent, the remaining is the target and the web shows the target without presenting zero consumption
- **Verification:** Backend: Automated · Web: Automated


#### TGT-014 · Without a target Día shows a quiet link
- **Delta:** new
- **Type:** Success
- **Given** a member without a target and with entries today
- **When** the member opens Día
- **Then** the consumed values are shown and Definir objetivo appears as a discreet link to Objetivo, with no invented target
- **Verification:** Web: Automated


#### TGT-015 · Remaining fiber needs both the target and the data
- **Delta:** new
- **Type:** Success
- **Given** a target with fiber and a day without fiber data, then a target without fiber and a day with fiber
- **When** the member reads each day
- **Then** the remaining fiber is absent in both and present only when the target and the totals have fiber
- **Verification:** Backend: Automated


### TGT-R04 · Objetivo segment
- **Delta:** new
- **Statement:** Nutrición MUST show Día, Recetas and Objetivo as segments under the page title, and Objetivo MUST show the active target with its source and effective date, an editor and the history.

#### TGT-016 · Nutrición shows Día, Recetas and Objetivo as segments
- **Delta:** new
- **Type:** Success
- **Given** a member on Nutrición
- **When** the member switches between the segments
- **Then** the segments sit under the page title, the selected one follows the URL and the date strip belongs only to Día
- **Verification:** Web: Automated


#### TGT-017 · Objetivo shows the active target and its history
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a member with two targets
- **When** the member opens Objetivo, edits the target and saves
- **Then** the active target, its source and effective date and the history are shown and the new target appears at the top of the history
- **Verification:** Web: Automated


#### TGT-018 · Objetivo and the Día summary work at three widths
- **Delta:** new
- **Type:** Success
- **Given** a member with a target and entries
- **When** the member opens Día and Objetivo at 1280, 768 and 390 px in light and dark
- **Then** the summary stays visible while the meals scroll, collapsing to one line on mobile, and the editor and history follow the shell patterns
- **Verification:** Web: Manual


### TGT-R05 · Design gate for targets
- **Delta:** new
- **Statement:** Objetivo and the Día summary with the target MUST have an accepted concept at 390 and 1280 px in light and dark that reuses the shell patterns, shows empty, loading, error and saved states, drafts Spanish copy at final length and records any deviation from DESIGN.md.

#### TGT-019 · The target screens have an accepted concept
- **Delta:** new
- **Type:** Success
- **Given** the Objetivo segment and the Día summary with remaining built by this propose
- **When** the concept is reviewed against the design gates
- **Then** it meets the gates, reuses the shell patterns and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual
