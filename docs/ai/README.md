# AI Reference for FitOS

This folder contains the AI material imported from `ai-expert-project`, rewritten
for FitOS (FastAPI + Next.js + PostgreSQL). It is reference material, not
implementation code. No application code, dependencies, or harness files exist in
`devExpert` yet.

## Why this is a port, not a copy

`ai-expert-project` is a Next.js e-commerce app. Its AI code is bound to products,
variants, the catalog, and a try-on flow, so copying it would import the wrong
domain. The reusable parts are structural:

- A single server-only provider boundary with typed, safe degradation.
- An environment contract with defaults and no secret exposure.
- A no-retry policy with an explicit timeout per operation.
- Grounded prompts that separate trusted instructions from untrusted data.
- Structured model output validated and reconstructed server-side.
- A fake-provider test strategy with an optional live smoke test.

In FitOS, all AI calls belong to the FastAPI backend under `modules/ai`. The
Next.js client never holds the API key and never talks to the inference gateway
directly.

## Documents

| Document | Purpose |
| --- | --- |
| `provider-boundary.md` | Provider adapter contract, configuration, degradation codes, Python port shape. |
| `environment.md` | Environment variables, defaults, status semantics, local setup, quota behavior. |
| `grounded-assistant.md` | Grounded chat over member data, prompt-injection separation, output validation, limits. |
| `extraction.md` | Structured recipe extraction and supervised assistant proposals, confidence, human review, anti-hallucination rules. |
| `image-operations.md` | Image-edit call pattern and its limited, optional role in FitOS. |
| `implementation-checklist.md` | Porting order, test strategy, and acceptance checks. |

## Inventory and disposition

Everything AI-related found in `ai-expert-project` and what happened to it:

| Source | Disposition |
| --- | --- |
| `src/lib/server/ai/config.ts` | Adapted into `provider-boundary.md` and `environment.md`. |
| `src/lib/server/ai/provider.ts` | Adapted into `provider-boundary.md` (degradation model, lazy client, no retries, secret boundary). |
| `src/lib/server/ai/chat.ts` | Pattern adapted into `grounded-assistant.md`; catalog-specific prompt and recommendation resolution are not portable. |
| `src/lib/server/ai/tryon.ts` | Pattern adapted into `image-operations.md`; try-on itself is out of FitOS scope. |
| `src/lib/server/ai/*.test.ts` | Test approach adapted into `implementation-checklist.md`; tests are not copied. |
| `docs/specs/ai-provider-config.md` | Source for the provider boundary and failure contract. |
| `docs/specs/chatbot-conversation.md` | Source for input limits, grounding, degradation, and accessibility. FitOS overrides the reference's no-history rule with 90-day member-deletable retention. |
| `docs/specs/chatbot-recommend.md` | Source for structured output and server-side reconstruction. Not a FitOS feature. |
| `docs/specs/tryon-upload.md`, `docs/specs/tryon-result.md` | Reviewed and rejected: e-commerce-specific and outside FitOS scope. |
| `src/app/api/chat/route.ts`, `src/components/chat/*` | Reviewed and rejected: e-commerce UI and transport. FitOS defines its own endpoints and UI. |
| `src/app/api/tryon/route.ts`, `src/components/tryon/*` | Reviewed and rejected: try-on is not a FitOS feature. |
| AI sections of `ARCHITECTURE.md`, `CONSTRAINTS.md`, `docs/technical-discovery.md` | Rules folded into these documents; no FitOS decision depends on the source app's architecture. |
| `.env.example` | Environment names adapted into `environment.md`; FitOS values are documented separately. |

## Non-negotiable rules

- AI is optional. FitOS must work fully without an API key; only AI-assisted
  surfaces degrade.
- The API key stays in the backend process. It never reaches the browser, logs,
  error bodies, fixtures, or documentation examples.
- No automatic retries. One explicit timeout per operation.
- Model output is untrusted: validate shape, cap size, and reconstruct any
  user-visible entity from database data.
- AI never writes directly to health, training, or nutrition records. It proposes;
  the member confirms.
- Deterministic calculations (calories, macros, volume, trends) are code, not
  model output.
- Log provider, model, operation, latency, token counts, and estimated cost. Do not
  log raw health data, prompts containing personal data, or completions by default.
