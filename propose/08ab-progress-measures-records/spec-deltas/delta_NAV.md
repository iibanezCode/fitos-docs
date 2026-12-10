# NAV — Shell and Hoy

## NAV

### NAV-R03 · Hoy
- **Delta:** modified
- **Statement:** Hoy MUST show the header, the Entreno and Progreso tiles and today's timeline; the Entreno tile MUST carry the training streak as a badge of completed weeks that opens its detail with the current streak, the best streak, this week's progress against the target and the rule in plain language; the Progreso tile MUST show the latest weight with its 14-day change, or «Sin tendencia todavía» with fewer than three measurements in those days, and «Sin mediciones» without any measurement; the empty state with the shortcut Crear tu primera rutina MUST appear only while the member has no completed sessions.

#### NAV-012 · Hoy shows the streak badge and its detail
- **Delta:** new
- **Requirement:** NAV-R03
- **Type:** Success
- **Priority:** High
- **Given** a member with a streak of 4 weeks, a target of 3 and 2 sessions this week
- **When** the member opens Hoy and taps the badge
- **Then** the Entreno tile shows «4 semanas» without flame or countdown, and the detail shows the current streak, the best streak, «2 de 3» for this week and the rule
- **Verification:** Web: Automated

#### NAV-013 · Hoy shows no badge without a streak
- **Delta:** new
- **Requirement:** NAV-R03
- **Type:** Success
- **Given** a member whose current streak is 0
- **When** the member opens Hoy
- **Then** the Entreno tile shows no streak badge and the weekly figures stay
- **Verification:** Web: Automated

#### NAV-014 · Hoy shows the latest weight and its change
- **Delta:** new
- **Requirement:** NAV-R03
- **Type:** Success
- **Given** a member with measurements today and in the last 14 days, and a member with one measurement
- **When** each opens Hoy
- **Then** the first sees the latest weight, the 14-day change and the waist only if recorded, and the second sees the latest weight with «Sin tendencia todavía»
- **Verification:** Web: Automated

#### NAV-015 · Hoy without measurements says so
- **Delta:** new
- **Requirement:** NAV-R03
- **Type:** Success
- **Given** a member with no measurements
- **When** the member opens Hoy
- **Then** the Progreso tile shows «Sin mediciones»
- **Verification:** Web: Automated

#### NAV-016 · The new Progreso screens have accepted concepts
- **Delta:** new
- **Requirement:** NAV-R04
- **Type:** Success
- **Given** the screens built by this propose
- **When** the concepts of Cuerpo and of the Entreno segment of Progreso are reviewed against the design gates
- **Then** each meets the gates, the week summary, the target sheet and the Hoy changes are drawn inside them and both are listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual
