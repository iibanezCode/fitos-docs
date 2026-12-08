# AI Implementation Checklist

Status: planning aid. Use when the AI epic starts, not before.

## Porting order

1. Add `modules/ai/config.py` with environment parsing and the public config object.
2. Add `modules/ai/provider.py` with the typed result, error classification, lazy
   client, timeouts, and no-retry policy.
3. Add `modules/ai/errors.py` or a shared dictionary for degradation codes and
   user-facing messages.
4. Add a fake provider used by tests and local development without a key.
5. Build the first real use case (grounded assistant or recipe extraction), not
   both at once. On the demo path the assistant comes first (decision D03 of
   `12bc-ai-assistant-minimum`).
6. Add routes with input validation, authorization, size limits, and safe errors.
7. Add UI states: idle, loading, degraded, retry, and success.
8. Add usage logging and cost estimates.
9. Add documentation and an optional live smoke test.

## Backend layout

```text
modules/ai/
  config.py          # env parsing, defaults, status
  provider.py        # adapter, client cache, error classification
  degradation.py     # codes and messages
  schemas.py         # request/response and model-output schemas
  service.py         # use-case orchestration
  router.py          # authenticated endpoints
  tests/
    test_config.py
    test_provider.py
    test_service.py
    test_router.py
```

Keep provider calls out of routers and out of SQLAlchemy models. Routers validate
transport, services load authorized data, the provider runs one operation.

## Test strategy

- Unit-test config parsing with injected mappings: default, valid, malformed URL,
  malformed model, missing key.
- Unit-test error classification with synthetic exceptions for 429, 401, 403, 5xx,
  408, DNS, reset, timeout, invalid URL, and unknown errors.
- Assert that a missing key or invalid configuration performs no provider call.
- Use a fake client that captures model, messages, timeout, and options, and returns
  controlled output.
- Test malformed, empty, oversized, and schema-invalid model output.
- Test authorization: a member cannot ground a request in another member's data; a
  professional without a scope cannot read scoped data.
- Test that no error response contains a key, prompt, raw provider body, or stack
  trace.
- Frontend tests cover degraded, loading, retry, and accessible announcements.
- One opt-in live smoke test may call the real gateway. It is never required for CI
  and never prints secrets.

## Acceptance checks

- App starts and all non-AI flows pass without `DEVEXPERT_API_KEY`.
- AI failure never blocks a core action.
- No `NEXT_PUBLIC_*` AI variable exists.
- No retry loop; every call has an explicit timeout.
- Every model output is parsed and validated before use.
- Every user-visible entity is reconstructed from server data.
- Every AI write is a proposal until the member confirms.
- Deterministic numbers are computed in code.
- Logs contain no key, raw health data, full prompt, or completion by default.
- Degradation messages are constant, safe, and ready for i18n.
- The assistant replies in the member's UI locale (Spanish in the MVP) and never
  translates stored exercise, food, recipe, or routine names.

## Decisions and implementation checks

- Provider and models are resolved: DevExpert Inference is the default, with model ids
  from environment variables after a smoke test. The adapter still allows another
  OpenAI-compatible provider.
- The assistant is a global surface in the MVP. Recipe extraction has its own review
  screen under Nutrición; there is no inline assistant inside the editors.
- Conversations persist for 90 days from the last message and are member-deletable.
  Expired conversations are hard-deleted with their message content; only an expiry
  audit event remains. Export includes the conversation text and supervised action
  state, not provider or cost metadata.
- The first use case in the original plan was recipe extraction, because it has clear
  fixtures and review states; the grounded assistant followed. Imports remain
  deterministic and are not an AI use case.
- Demo path (2026-12-08, D03 of `12bc-ai-assistant-minimum`): the order is inverted and
  supersedes the point above. The assistant is built first and recipe extraction (12a)
  is skipped because it needs recipes (10b) and image operations; it stays for a later
  propose.
- Demo path (D02 of `12bc-ai-assistant-minimum`): propose 09 (plans and entitlements) is
  not implemented, so the entitlement check required by the grounded assistant is
  replaced by `FITOS_AI_ASSISTANT_ENABLED`. When 09 arrives, an addressing task replaces
  the flag with the entitlement check.
- Measure token and latency budgets before adding a second AI surface.
