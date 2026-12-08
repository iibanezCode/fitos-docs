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

## Review of D01 to D16 and new decisions (2026-12-08, propose session)

D01 to D16 were reviewed one by one and confirmed. The points below refine them or add decisions the plan did not cover.

| # | Decision | Reason |
| --- | --- | --- |
| D17 | D01 confirmed. The skipped proposes can be done later; the only known cost is replacing the flag of D02 with the entitlement check when 09 arrives, as an `addresses` task over the assistant routes. | Skipped work does not block 12bc. |
| D18 | D02: the web asks `GET /ai/status` (`{enabled, provider, configured}`, never the key), the only assistant route that does not answer `403 assistant_disabled` when the flag is off. It tells off from missing key. The top bar button stays visible. Replaces the earlier choice of detecting the 403, after a clash with `contracts/ai-api.md`. | Already in the contract; separates off from not configured. |
| D19 | D05: two model calls per turn (planning, then answering). Basic usage log in application logs: operation, provider, model, latency, token counts and acceptance, with no content or health data. No usage table or screen. | `docs/ai/grounded-assistant.md`, Logging. |
| D20 | D06: `FITOS_AI_PROVIDER` defaults to `real` (DevExpert Inference, key in the backend only). `fake` must be set explicitly. The real provider without a key degrades with `missing_api_key`. | A real environment must never answer with scripted data. |
| D21 | D07: "today" and every day boundary use the member's profile timezone (default `Europe/Madrid`). Range is inclusive, ends no later than today and spans at most 90 days. | Same rule as Hoy and Nutrición. |
| D22 | D08: a reply with a number outside the turn's figures or range is discarded as `provider_error` inside `200 {degraded}`, the user turn is not stored and no figures are shown. Only digits count as numbers. No retry. Replaces the earlier choice of a dedicated code and shown figures, after a clash with the contract. | D05 has no retries; failed turns never become context. |
| D23 | D09: the refusal is decided in the planning call. When it is `medical` the answering call is not made. Enough for the demo; real model quality is not guaranteed. | Product owner's choice. |
| D24 | D10: the assistant never assumes. If the meal label or the day is missing for `log_meal`, the reply asks and no action is created; the day is today or past. For `create_routine`, exercises are resolved on the server against the existing catalog; unmatched ones are listed and left out, and with none matched there is no action. | Macros and exercises must come from stored data. |
| D25 | D11: Revisar navigates with `?ai_action=<id>`; the owning screen reads `GET /ai/actions/{id}` and prefills. Actions are `pending`, then `accepted` or `discarded`, both terminal; any later `discard` or `accepted` call on a resolved action returns `409 already_resolved`, including a repeat of the same one. Saving different data than proposed still counts as `accepted`. Actions of any status are deleted with their conversation. | Survives reloads; the client never invents data; as in the contract. |
| D26 | D12: conversations carry a foreign key to the member with cascade, so a future account deletion removes them. Member export and account deletion do not exist in the backend and stay for their own proposes. `python -m app.ai.expire` is run by hand or by an external cron; the app has no scheduler. | Nothing to build against today. |
| D27 | D13: the top bar button is the only entry point at every size. This deviates from `docs/member-global-surfaces.md` (sidebar Herramientas, overflow, avatar menu) and is recorded as a deviation. The button does not depend on the flag. | Time to a demo. |
| D28 | D14: variables passed to the backend only: `DEVEXPERT_API_KEY`, `DEVEXPERT_BASE_URL`, `DEVEXPERT_CHAT_MODEL` (both calls), `FITOS_AI_ASSISTANT_ENABLED`, `FITOS_AI_PROVIDER`, `FITOS_AI_PLANNING_TIMEOUT_SECONDS` (15) and `FITOS_AI_ANSWERING_TIMEOUT_SECONDS` (30). `CHAT_PRO`, `IMAGE` and `EMBEDDING` are not used. | Only what 12bc reads. |
| D29 | D15: the web concept is the first web task and must be accepted with a date in `DESIGN.md` before the chat UI task starts. | Avoids the NUT-029 outcome of 10a. |
| D30 | Spec modules: only the new module `AIA`, with 42 provisional cases in 9 requirements (flag, degradation, conversations, read turn, figures, limits, actions, expiry, entry point and environment). `NUT` and `RTN` do not change: the prefill from `ai_action` is verified in `AIA`. No `NAV` change (D27, as 10a did with Nutrición). Replaces the earlier choice of modified NUT and RTN cases. | Keeps one owner for the new behavior. |
| D31 | Tasks: backend T01 `ai` core (config, provider, fake, degradation, flag), T02 conversations, chat turn with read tools, figure guard, medical refusal and expiry, T03 actions; web T01 concept, T02 chat UI (button, `/app/asistente`, off state, delete), T03 Revisar with prefill in add food and the routine editor; infra T01 environment. No sprints. | Product owner's choice. |
| D32 | One shared contract `ai-api` between backend and web, verified by tests in both repos. | Same as `nutrition-api` in 10a. |
| D33 | No streaming: the turn returns one validated JSON response. One in-flight turn per conversation; a second one answers `409`. | The figure guard needs the whole reply. |
| D34 | The real provider is verified by a manual smoke point with a real key (a read question with figures, a `log_meal`, a `create_routine`, a medical question), recording which path ran. No live test in CI. | `docs/ai/environment.md`, Verification without a key. |
| D35 | The Asistente screen lists conversations with a title that is the first 60 characters of the first message, set by the server and returned as `title` by `GET /ai/conversations`, the date of the last message and delete with confirmation. No rename or search. Conversations without messages are not listed. | Product owner's choice. |
| D36 | The fake provider is deterministic and keyword-scripted (nutrition, workouts, log a meal, create a routine, medical, generic). It proves contracts and demos the flow; it says nothing about real quality. | Demos without a key. |
| D37 | The answering call receives only aggregates computed in code, names of foods, exercises and routines that were found, and the history of 10 turns. Never email, name, member id, free-text notes or body weight unless the question asks for it. A case captures what the fake receives. | `docs/ai/grounded-assistant.md`, Grounding rules. |

Future, not decided: hardening the chat with security patterns such as the sandwich of instructions, possibly as its own propose. It is not part of 12bc.

## Values confirmed by the product owner (2026-12-08)

Proposed in the draft and accepted as written: routine proposal limits (1 to 10 exercises, 1 to 10 sets, 1 to 100 reps), message length 2000, history of 10 turns, and the audit table for expiry having no export or screen.

## Notes

- Case IDs are provisional (`AIA-NEW-...`) and become permanent at freeze.
- Updating `docs/ai/grounded-assistant.md` and `implementation-checklist.md` for D02 and D03 is part of the docs commit that accompanies the freeze.
