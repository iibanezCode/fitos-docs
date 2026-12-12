# EXC — Exercise library

## EXC

### EXC-R01 · Custom exercises
- **Delta:** modified
- **Reason:** Evidence refreshed to the cardio kind (statement unchanged).
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:228 · create
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:180 · validate
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/routines/ExerciseSheet.tsx:11 · ExerciseSheet

### EXC-R05 · Library and detail
- **Delta:** modified
- **Reason:** Library and detail qualified as strength, cardio is in EXC-R08.
- **Statement:** The library MUST list the catalog and the member's own exercises ordered by name with search, a Mis ejercicios filter and an Archivados view, and the detail of a strength exercise MUST show its name, its muscle group and equipment when known, the routines that use it, the number of finished sessions and completed sets, the last performance and the best set of the member's finished sessions, with the figures missing shown as «Sin registro» and never as zero (the detail of a cardio exercise is defined in EXC-R08); the library MUST be reachable from a link in Rutinas and the detail from the library, and catalog exercises expose no muscle group or equipment.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:87 · library
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:138 · history_summary
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/exercises/ExerciseLibrary.tsx:14 · ExerciseLibrary

### EXC-R06 · Picker and creation sheet
- **Delta:** modified
- **Reason:** Picker qualified by kind, cardio pickers are in EXC-R08.
- **Statement:** The exercise picker of the routine editor and of the session logger MUST include the member's own active exercises of the kind it offers, marked as propios (the cardio pickers are defined in EXC-R08), and MUST let the member create one from a sheet opened over the picker, without leaving the flow or losing unsaved input; a duplicate name MUST offer the existing exercise, a failed save MUST keep the typed values and offer a retry, and the created exercise MUST be added to the routine or session being edited.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/catalog/service.py:78 · picker
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/routines/ExercisePicker.tsx:7 · ExercisePicker
