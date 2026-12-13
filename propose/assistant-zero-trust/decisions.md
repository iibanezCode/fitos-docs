# Decisions: assistant-zero-trust

## Plan agreed with the product owner (2026-12-13)

The zero trust sandwich pattern seen in class (three layers: input filters, isolated LLM core, output filters and tools) is applied to the assistant. Each decision was agreed one by one.

| # | Decision | Reason |
| --- | --- | --- |
| D01 | Backend only, in parallel with `nature-overhaul`. No web, infra or contract change. | Product owner's choice; the gap is on the server. |
| D02 | Scope is the three layers: layer 1 input filters, layer 2 isolated core, layer 3 reinforcement with adversarial tests and an injection evaluation. | Product owner's choice. Layer 3 already exists in large part (`scrub`, `allowed_numbers`, `filter_sources`, allowlist, human confirmation), so it is reviewed and tested, not rebuilt. |
| D03 | Detectors are rules and regex of our own for personal data and injection, no new dependency (no Presidio, DeBERTa or Llama Guard). | Product owner's choice; keeps the container light. Less robust than trained models, which the adversarial corpus measures. |
| D04 | Personal data (email, phone, DNI or NIE, IBAN, card) is masked with markers, sent and stored masked, and the member is told in the reply text. | Product owner's choice; the data never reaches the provider, the database or the logs. The notice is a constant sentence prefixed to the reply because the web only knows the current message shape. |
| D05 | A blocked message (injection rules or unsafe verdict) answers 200 with a constant Spanish text, no tools, figures or action, and the provider is not called by the filters. | Product owner's choice; reuses the medical refusal shape. |
| D06 | The web accepts `refusal` only as `null` or `medical` (`fitos-web/app/assistant/api.ts`), so the blocked answer keeps `refusal` as it is, the turn is not stored and the message is returned with a generated id. | Derived from D01 and D05: avoids a new value the web would reject and keeps injection text out of the stored history and of the next context. The plan must confirm the exact return. |
| D07 | The guardrail verdict is merged into the planning call, which already returns the medical refusal. No extra provider call per turn. | Product owner's choice; cost and latency. Residual risk: the same model plans and judges, which layer 1 rules and layer 3 validation cover. |
| D08 | Fail closed: a missing or malformed verdict, or a failed planning call, degrades the turn with the existing codes and calls no tool and no answering call. | Product owner's choice; zero trust. |
| D09 | New requirements AIA-R11 (input filters), AIA-R12 (isolated core) and AIA-R13 (hardened output and evaluation) in the closed AIA module, which already has code evidence. No existing item is modified. | Smallest change to a closed module. |
| D10 | Three serial tasks in `fitos-backend`: T01 layer 1, T02 layer 2, T03 layer 3 and the evaluation. | One task per repo at a time; T02 reuses the refusal of T01 and T03 evaluates both. |
| D11 | Test links: `classname` `tests.test_ai_input_filters`, `tests.test_ai_isolation`, `tests.test_ai_hardening` and `tests.test_ai_adversarial`, and `name` the title in snake case with the `test_` prefix. | Convention of 12bc. |

## Notes

- Case IDs allocated at freeze (nature-overhaul already held AIA-043 to 045 and AIA-R10): AIA-046 to AIA-056. AIA-056 is the manual evaluation against the real provider, as AIA-042 is for the smoke test.
- `docs/ai/grounded-assistant.md` must describe the three layers once delivered.
- Open for the plan, not for the proposal: the exact delimiter format, the injection rule list and the marker names.
