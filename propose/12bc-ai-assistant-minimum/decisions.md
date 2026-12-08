# Decisions: 12bc Minimal AI assistant

## Plan agreed with the product owner (2026-12-08)

Stages 12b (assistant) and 12c (supervised actions) of propose 12, reduced. It is frozen only after `10a-nutrition-minimum` is delivered, because it reads and prefills nutrition data. It has its own deliver.

| # | Decision | Reason |
| --- | --- | --- |
| D01 | Skipped on purpose: proposes 02 to 09 and 11 to 15, and 12a (recipe extraction), which needs recipes (10b) and image operations. | Time to a demo. |
| D02 | Propose 09 (plans and entitlements) is not implemented. The block on free members required by 12 is replaced by the environment flag `FITOS_AI_ASSISTANT_ENABLED`, default `false`. Off, every assistant route answers `403 assistant_disabled` and Asistente explains it with the input disabled. | Product owner's choice. |
| D03 | The first AI use case is the assistant, not recipe extraction. This inverts the order in `docs/ai/implementation-checklist.md`. | Recipes do not exist in this plan. |
| D04 | REF is `12bc-ai-assistant-minimum`, keeping the numbering of `proposes.md`. | Same as D03 of 10a. |
| D05 | AI module in FastAPI per `docs/ai/`: single provider boundary, typed result, one explicit timeout per operation (planning 15 s, answering 30 s, from the environment), no retries, safe degradation, secrets only in the backend. | `docs/ai/provider-boundary.md`. |
| D06 | A fake provider serves tests and demos without a key (`FITOS_AI_PROVIDER=fake`). Without the flag's provider and a key the real provider degrades with `missing_api_key`. | Product owner's request. |
| D07 | The global chat is read-only. Allowlisted read tools: `workout_summary`, `nutrition_summary`, `find_food`, `find_exercise`. Range at most 90 days and not after today; an invalid range returns `invalid_range`. | Product owner's choice. |
| D08 | Numbers come from code: the reply is discarded if it contains a number that is not in the turn's figures or range, and the figures are also shown from a server-built list. | Product owner's choice. |
| D09 | Medical interpretation: the model flags `refusal: medical` and the server returns constant copy with no tools, figures or action. The fake provider proves the contract, not real model quality. | Product owner's choice. |
| D10 | Only two actions: `log_meal` and `create_routine`. `adjust_nutrition_target` and any other type are dropped. `log_meal` uses only foods that already exist in the member's foods; unmatched items are listed and the member creates them by hand. | Macros must not come from the model. |
| D11 | Revisar opens the owning screen (add food, routine editor) with the data filled. Saving there is the acceptance; the web then calls `POST /ai/actions/{id}/accepted`, which is informational. Discard writes nothing. The existing nutrition and routine routes do not change. | Product owner's choice. |
| D12 | Conversations are private and expire 90 days after the last message through a lazy sweep on list and create plus `python -m app.ai.expire`; hard delete with an expiry audit event (own table, no screen). Members can delete them after confirming. | Product owner's choice. |
| D13 | Entry point: an Asistente button in the shell top bar and the route `/app/asistente`. No NAV case changes. | Product owner's choice. |
| D14 | A task for `fitos-infra` passes the AI settings to the backend only and documents them in `.env.example`, with a manual point. | Product owner's choice. |
| D15 | Design gates: one concept, chat with an action card, reusing shell patterns. Together with Día and add food of 10a these are the three concepts of the demo. | Time. |
| D16 | Test link conventions and the `addresses` rule are the same as D13 and D14 of 10a. | Lessons from v0.1.0. |

## Values confirmed by the product owner (2026-12-08)

Proposed in the draft and accepted as written: routine proposal limits (1 to 10 exercises, 1 to 10 sets, 1 to 100 reps), message length 2000, history of 10 turns, and the audit table for expiry having no export or screen.

## Notes

- Case IDs are provisional (`AIA-NEW-...`) and become permanent at freeze.
- Updating `docs/ai/grounded-assistant.md` and `implementation-checklist.md` for D02 and D03 is part of the docs commit that accompanies the freeze.
