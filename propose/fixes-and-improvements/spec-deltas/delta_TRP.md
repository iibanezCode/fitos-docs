# TRP — Progreso training

## TRP

#### TRP-034 · The Cardio block works at three widths
- **Delta:** modified
- **Requirement:** TRP-R07
- **Type:** Success
- **Given** a member with cardio sessions of more than one hour a week
- **When** the member opens Progreso Entreno at 1280, 768, 640, 390 and 360 px in light and dark and at 200% zoom
- **Then** the bars, the summary and the table follow the shell patterns, the axis labels read in full («1 h 40 min», «30.589») inside the chart at 640, 390 and 360 px, none starts to the left of its chart, they stay legible, and nothing is clipped
- **Verification:** Web: Manual

#### TRP-020 · Entreno in Progreso works at three widths
- **Delta:** modified
- **Requirement:** TRP-R05
- **Type:** Success
- **Given** a member with sessions
- **When** the member opens the week summary, the target sheet and the Entreno segment at 1280, 768, 640, 390 and 360 px in light and dark
- **Then** the layout follows the shell patterns, the actions are reachable on mobile, the axis labels of the volume and progression charts read in full inside their charts («1 h 40 min», «30.589», «15.294,5») and nothing is clipped
- **Verification:** Web: Manual
