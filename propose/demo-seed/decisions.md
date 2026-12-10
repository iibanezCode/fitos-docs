# Decisions: demo data seed

## Plan agreed with the product owner (2026-12-10)

Release v0.5.0 is delivered and the specs are closed. Each decision was agreed one by one.

| # | Decision | Reason |
| --- | --- | --- |
| D01 | One propose and one deliver, REF `demo-seed`, new spec module DEM (Demo data). No existing module is modified. | Product owner's choice; the seed is a new capability, not a change of SYS. |
| D02 | Demo members are identified by the email domain `demo.fitos.local`. No schema change, no migration. | Product owner's choice; `--reset` deletes by domain. |
| D03 | One demo member with everything populated. No onboarding profile; the onboarding is shown by registering a new member by hand. | Product owner's choice. |
| D04 | No AI conversations are seeded; the demo uses the real provider. | Product owner's choice. |
| D05 | Protection: the seed refuses to run unless `FITOS_ALLOW_DEMO_SEED` is `true`. No `FITOS_ENV` variable is introduced. | Product owner's choice; explicit and easy to set in dev and demo. |
| D06 | The code lives in `fitos-backend` as `app/seed_demo.py` (`python -m app.seed_demo [--reset]`) so it reuses the models and the existing nutrition calculation and routine snapshot; `fitos-infra/scripts/seed-demo.sh` runs it in the backend container and the infra README documents it. | Product owner's choice; avoids duplicating domain rules. |
| D07 | Data is in Spanish. | Product owner's choice; matches the catalog and the UI. |
| D08 | Fixed, documented credentials: `demo@demo.fitos.local` and a fixed password of at least 12 characters in the infra README. The password is hashed with the real hasher. | Product owner's choice. |
| D09 | History of about 12 weeks at 3 sessions per week with dates relative to the run day and progressing weights; nutrition entries for the last 28 days. | Product owner's choice for the history; the 28 days is a drafting default to be confirmed at freeze. |
| D10 | Rerunning the seed the same day is idempotent. A rerun on a later day needs `--reset`, because dates are relative. | Drafting default, to be confirmed at freeze. |
| D11 | The Spanish data content (names of foods, recipes and routines) is chosen in the plan of each task, not in this proposal. | Keeps the proposal about behavior. |
| D12 | Test links follow the conventions of D15 of 10bc: backend `classname` `tests.test_dem` and `name` `test_<title in snake case>`. Plans MUST create tests with exactly these names. | Lesson from v0.1.0. |

## Notes

- Case IDs were provisional (`DEM-NEW-...`) and are now permanent: DEM-001 refuses, DEM-002 allowed, DEM-003 login, DEM-004 routines, DEM-005 history, DEM-006 nutrition, DEM-007 idempotent, DEM-008 reset, DEM-009 script.
- No contract is added: the seed is a command and uses no new API.
- SES, HIS, ACC and AIA still lack code evidence lines; the seed does not touch them, so it is out of scope here.
