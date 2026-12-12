# HIS — History and progress

## HIS

### HIS-R01 · Session history
- **Delta:** modified
- **Reason:** Evidence refreshed to the cardio rows (statement unchanged).
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/history/router.py:14 · sessions
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/history/router.py:27 · remove
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/history/service.py:59 · item
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/history/ConfirmDelete.tsx:5 · ConfirmDelete

### HIS-R02 · Weekly progress
- **Delta:** modified
- **Reason:** The Entreno segment of Progreso is defined once, in TRP-R05; HIS-012 is retired.
- **Statement:** Progreso MUST show the completed sessions, strength and cardio, and the volume of the strength sessions of the current Monday-to-Sunday week in the member's timezone, where volume is the sum of load times reps of completed sets, a cardio session adds no volume and a session belongs to the week of its started_at; what the Entreno segment of Progreso shows is defined by TRP-R05.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/progress/service.py:28 · week_progress
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/progress/WeekProgress.tsx:15 · WeekProgress

#### HIS-012 · Progreso shows the weekly segment
- **Delta:** removed
- **Reason:** Duplicate of TRP-018, which now covers the sessions, the volume and the read-only target of the segment. The ID stays reserved.
