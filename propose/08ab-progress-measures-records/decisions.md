# Decisions: 08ab body measurements, weekly target, records and streaks

## Plan agreed with the product owner (2026-12-10)

Release v0.6.0 is delivered and the specs are closed. This propose covers parts 08a (body measurements) and 08b (records and streaks) of propose 08 in one propose and one deliver, with two sprints. Each decision was agreed one by one.

| # | Decision | Reason |
| --- | --- | --- |
| D01 | One propose and one deliver, REF `08ab-progress-measures-records`, new spec modules BDY (Body measurements) and TRP (Training progress). Sprint `08a-body-measurements` first, then `08b-training-progress`. | Product owner's choice. |
| D02 | Progreso gains the segments Cuerpo (default) and Entreno. The Nutrición segment and its adherence charts are out of scope. | Product owner's choice; `progreso-tab.md` lists three segments but 08 only covers the first two. |
| D03 | The Entreno segment shows the week figures with the target, records, the streak, the exercise progression with an exercise selector and weekly volume bars. A finish summary reports the records a session beats. | Product owner's choice. |
| D04 | Hoy shows the streak badge on the Entreno tile with a detail sheet and the latest weight with its 14-day change on the Progreso tile. No weight sparkline. | Product owner's choice for the two items; the sparkline is a drafting default left out to keep the scope. |
| D05 | Edits and deletes of measurements write no audit entry in this propose; the audit trail belongs to propose 15 and the model does not block it. | Product owner's choice. |
| D06 | No range selector: Cuerpo shows the last 90 days and the volume and progression charts the last 12 weeks. The 7/30/90 selector and the cardio metrics stay in 08c. | Product owner's choice. |
| D07 | The demo seed gains about twelve weeks of weight and waist measurements, a weekly target of 3 and sessions aligned to Monday-to-Sunday weeks so that the streak is visible. DEM-R03 and DEM-005 are modified and DEM-NEW-measurements is added. | Product owner's choice; without it the demo does not show the new screens. |
| D08 | Design gates: two concepts, Cuerpo and the Entreno segment of Progreso. The week summary, the target sheet and the Hoy changes are drawn inside them. Recorded as an agreed deviation from the per-screen gate, as in D13 of 10bc. | Product owner's choice. |
| D09 | The weekly session target is an integer from 1 to 14, default 3, stored with the Monday from which it applies. A change applies from the next Monday and a second change before then replaces the first. | Drafting default consistent with `entreno-tab.md`; the 1 to 14 range is to be confirmed at freeze. |
| D10 | The streak counts consecutive complete weeks that met the target, with no grace week and the current week never counting. Weeks before the first session count as not met. | `hoy-dashboard.md` streak rules; the rule about weeks before the first session is a drafting default. |
| D11 | Measurement limits: weight 20.0 to 500.0 kg and waist 30.0 to 300.0 cm with at most one decimal, note up to 200 characters, one per date, never after today in the member's timezone. The web converts lb to kg before sending. | Drafting defaults; the ranges are to be confirmed at freeze. |
| D12 | Trend: a point exists where at least three measurements fall in the 7 days ending that date, or else in the 14 days ending it, as their mean. The change over the window is the last trend value minus the first. The Hoy change is the latest weight minus the earliest weight of the last 14 days with at least three measurements. | `progreso-tab.md` data rules made precise; the formulas are drafting choices. |
| D13 | Records use completed sets of load above zero in non-deleted finished sessions; ties go to more reps, then the earlier date; no estimated one-rep max, no badges. A session reports a new record only when an earlier session already had a weighted set of that exercise. | `entreno-tab.md` and `progreso-tab.md`; the first-time rule is a drafting default to avoid a notice on every new exercise. |
| D14 | All routes are in the shared contract `progress-api` (extended in `e9a8205`) and the finish summary adds `new_records` to `session-api`. `GET /progress/week` is unchanged and still has no target and no streak, so HIS-005 stays valid. | Keeps the propose 01 contract intact. |
| D15 | Test links follow D15 of 10bc: backend `classname` `tests.test_bdy`, `tests.test_trp`, `tests.test_ses` or `tests.test_dem` and `name` `test_<title in snake case>`; web `classname` `tests/bdy.test.tsx`, `tests/trp.test.tsx`, `tests/nav.test.ts` or `tests/ses.test.ts` and `name` the title in snake case. Plans MUST create tests with exactly these names. | Lesson from v0.1.0. |
| D16 | Review 2026-12-10 (revision `4620cbc`): the demo must not look empty, so the seed places the 3 weekly sessions on Monday, Wednesday and Friday and the current week holds those that fall before the day the seed runs (DEM-005 modified). T04 is not reopened: T05 fitos-backend is added, addresses T04 and covers DEM-005 and DEM-010. | Product owner's choice; the first draft left the current week with 0 sessions. |

## Notes

- Case IDs were provisional and are now permanent: BDY-001 to BDY-017 and TRP-001 to TRP-020 in the order of the delta files, NAV-012 to NAV-016 (streak badge, no badge, weight, no weight, concepts) and DEM-010 (measurements and a streak).
- NAV is a closed module, so NAV-R05 got code evidence in `22c1c86` before the freeze, as the harness requires for a module that is modified.
- Cases that name both Backend and Web Automated have one point for each platform. BDY-001, BDY-004 and TRP-002 use a shared `progress-api` point with producer and consumer tests; SES-010 keeps its `session-api` point.
- Modified existing items: NAV-R03, HIS-012, SES-R03, SES-010, DEM-R03 and DEM-005.
- The sprint order is advice: 08a is backend T01 and web T01; 08b is backend T02, T03 and T04 and web T02 and T03.
- Charts need a charting approach in `fitos-web`; the plan of each web task chooses it and records it as a local decision.
