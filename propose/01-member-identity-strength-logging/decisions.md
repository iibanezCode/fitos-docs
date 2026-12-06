# Decisions: 01 Member identity and routine-based strength logging

## Settled before drafting (2026-12-06, product owner)

Source: `docs/proposes.md`, "Decisions already settled for 01". Not asked again.

| # | Decision | Recorded in |
| --- | --- | --- |
| D01 | Logger hides the bottom bar while a draft; finished-session detail keeps it | `entreno-tab.md`, `information-architecture.md`, `DESIGN.md` v2.1 |
| D02 | Starting a routine with a draft opens a sheet: continue, discard and start, cancel | `entreno-tab.md` |
| D03 | Stale save: Terminar disabled until the latest version is loaded; unsaved input kept as a read-only list | `entreno-tab.md` |
| D04 | No weight/reps steppers; numeric keypad and copy-previous-set | `entreno-tab.md`, `information-architecture.md` |
| D05 | Three tabs (Hoy, Entreno, Progreso); Nutrición joins with propose 10 | `information-architecture.md`, `DESIGN.md` v2.1 |
| D06 | Onboarding asks only the display name; timezone from the browser, Europe/Madrid fallback | `information-architecture.md`, `proposal-backlog.md` |
| D07 | Minimal Hoy: header, Entreno and Progreso tiles, today timeline, empty-state shortcut | `hoy-dashboard.md` |
| D08 | Weekly session target and streak deferred to 08b | `entreno-tab.md` |
| D09 | Entreno hero with three states, no free session | `entreno-tab.md` |
| D10 | Routines only have Editar; duplicate, archive, delete go to 05 | `entreno-tab.md` |
| D11 | Seed catalog: about 60 strength exercises, Spanish names, English slug; muscle group and equipment stored, not shown; product owner reviews the list before the migration | `entreno-tab.md` |
| D12 | kg/lb toggle in Ajustes > Perfil; kg default; metric storage | `entreno-tab.md` |
| D13 | Timezone change recalculates weeks at read time; Ajustes warns before saving | `entreno-tab.md` |
| D14 | One propose, one deliver; fallback split (identity and shell vs. routines and logging) keeping one deliver if planning balloons | `proposes.md` |

## Decided in this session

| # | Decision | Reason |
| --- | --- | --- |
| D15 | Web verification uses an automated suite (Vitest and Playwright or equivalent) declared in `product.yaml` by T01/fitos-web. Visual and tactile checks stay manual. | The logger and the conflict state cannot be validated repeatably by hand. |
| D16 | Pending concepts are produced inside T01/fitos-web and tracked as manual points of case `shell-design-gates` (one per concept). No separate docs task, because docs is not a task repository. | Product owner's choice. |

## Confirmed defaults (2026-12-07, product owner)

Proposed in the draft and accepted as written.

| # | Decision | Alternative rejected |
| --- | --- | --- |
| D17 | A session belongs to the day and week of its `started_at` in the member's current timezone. | Use the finish time. |
| D18 | Hoy shows the empty state only while the member has no completed sessions; with history but none today, the timeline shows a short «sin sesiones hoy» line. | Show the empty state whenever today has no sessions. |
| D19 | Changing the password in Seguridad keeps the current session and revokes the others. Seguridad lists sessions and lets the member end others. | Password change revokes nothing; no session list. |
| D20 | Progreso in 01 has no `?rango=`; only `?segmento=rutinas\|sesiones` exists in Entreno. | Reserve `?rango=` now. |
| D21 | CSRF protection and access/refresh token lifetimes from `release-readiness.md` 2.1 are plan-level technical decisions of T02/fitos-backend, not cases here. | Add cases. |
| D22 | The picker search ignores letter case only (not accents). | Also ignore accents. |
| D23 | Starting a session creates one pending set per target set with target reps and an empty load. | Prefill load from "Última vez". |

## Notes

- Test links in the points (JUnit classname and name) follow the convention `tests.test_<module>` / `tests/<module>.test.ts` and are provisional until the plans fix the files; a mismatch is resolved by proposal review.
- Design gates of `proposes.md` apply to every new screen; the accepted mobile concepts are in `docs/design/concepts/01/` (access, Entreno, logger).
