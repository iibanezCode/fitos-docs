# TRP — Training progress

## TRP

### TRP-R05 · Entreno in Progreso and the week summary
- **Delta:** modified
- **Reason:** Progreso Entreno shows sessions, volume and the read-only target; the active days appear only in the week summary.
- **Statement:** The Entreno week summary MUST show the sessions of both kinds, the strength volume, the active days and the target of the current week with the action Editar objetivo, once the member has a session; the Entreno segment of Progreso MUST show the sessions of both kinds, the strength volume and the target as read-only context but not the active days, which only the week summary shows, the records, the exercise progression with a strength exercise selector, the weekly volume bars and the Cardio block.
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/progress/WeekSummary.tsx:15 · WeekSummary
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/progress/WeekProgress.tsx:15 · WeekProgress

### TRP-R06 · Cardio in the target, days and streak
- **Delta:** modified
- **Reason:** The range selector does not exist.
- **Statement:** A cardio session MUST count as a session in the weekly target, in the active days and in the training streak exactly as a strength session does, and MUST NOT create volume, records, new records or exercise progression; the exercise selector and the weekly volume of Progreso MUST stay strength only and MUST NOT switch to duration or distance.

#### TRP-018 · The Entreno segment shows records, progression and volume
- **Delta:** modified
- **Requirement:** TRP-R05
- **Reason:** Covers the segment that HIS-012 described; the test that already exercises it is linked and the figures are the sessions, the volume and the read-only target.
- **Type:** Success
- **Priority:** High
- **Given** a member with several weeks of sessions
- **When** the member opens Progreso and selects Entreno
- **Then** the segment shows the sessions, the volume and the read-only target of the week, the records list, the exercise progression with a selector and the weekly volume bars, each chart with a text summary and a table
- **Verification:** Web: Automated

#### TRP-028 · The weekly volume stays strength only when most sessions are cardio
- **Delta:** modified
- **Requirement:** TRP-R06
- **Reason:** The title reused the discarded notion of a mostly cardio range.
- **Type:** Success
- **Priority:** High
- **Given** Progreso Entreno where most sessions of the last 12 weeks are cardio
- **When** the member reads the weekly volume chart, its summary and the exercise selector
- **Then** the volume bars and their text summary describe strength only and say nothing about a switch, the selector lists strength exercises only and the cardio sits only in the Cardio block
- **Verification:** Web: Automated

#### TRP-029 · The week summary counts cardio sessions
- **Delta:** modified
- **Requirement:** TRP-R06
- **Reason:** The active days appear in the Entreno week summary only.
- **Type:** Success
- **Given** a week with a strength session of 1000 kg and a cardio session
- **When** the member opens the Entreno week summary and Progreso
- **Then** the Entreno week summary shows 2 sessions against the target, the active days count both and the volume shows 1000 kg, and Progreso Entreno shows the same 2 sessions and the 1000 kg with the target read-only and without active days, so the cardio adds nothing to the volume
- **Verification:** Web: Automated
