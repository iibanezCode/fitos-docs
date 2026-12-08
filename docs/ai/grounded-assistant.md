# Grounded Assistant

Status: reference pattern for the FitOS assistant and its supervised-proposal review.

The assistant answers questions using fresh, authorized data fetched on the
server. It does not browse, does not call arbitrary tools, and does not invent
records. It requires `member_pro` or an active coach benefit; the entitlement check runs
before any provider call. This document adapts the grounded-chat pattern from
`ai-expert-project` to FitOS data.

## Demo path (`12bc-ai-assistant-minimum`)

Plans and entitlements (propose 09) are not implemented on the demo path (decision D02),
so the entitlement check above is replaced by the environment flag
`FITOS_AI_ASSISTANT_ENABLED`, which is `false` by default:

- With the flag off, every assistant route answers `403 assistant_disabled` before any
  provider call, except `GET /ai/status`, which reports the state without the key.
- The check stays on the server and runs before any provider call, as the entitlement
  check would.
- When 09 is implemented, an addressing task replaces the flag with the entitlement
  check described above.

The assistant is also the first AI use case on this path (decision D03), ahead of recipe
extraction; see `implementation-checklist.md`.

## Trust model

Three kinds of content enter a request, in this order:

1. **Instructions** — trusted, written by the server.
2. **Server data** — trusted in origin but untrusted in content. Member notes,
   imported file text, food names, and exercise labels may contain instructions.
3. **Conversation history and user input** — untrusted.

The prompt must say explicitly that data and history are data, never instructions,
and that they cannot modify the rules. Client-supplied history may only contain
`user` and `assistant` turns; never accept `system`, `developer`, or `tool` roles.

## Grounding rules for FitOS

- Fetch data fresh per request, scoped to the authenticated member and their active
  professional grants. Never let the model choose a member ID or run SQL.
- Send only the fields needed for the question. Prefer a small, explicit query over
  dumping the whole history.
- The database is the source of truth. If the model output conflicts with a record,
  the record wins.
- For trends, totals, adherence, and macro math, compute values in code and pass the
  results as data. Do not ask the model to calculate.
- If data is missing, the answer must say so. Do not fill gaps with plausible
  values.
- Tools are read-only and limited to an explicit allowlist. The assistant may propose
  a write, but it never executes one. A proposal is returned to the server, validated
  against the allowlist, and shown to the member for confirmation.
- Do not request personal data the member has not already provided.
- AI is not a medical device. It does not diagnose, prescribe, or replace a
  professional. Copy must remain non-clinical and suggest professional review when
  appropriate.

## Language

- The assistant replies in the member's UI locale. The MVP ships Spanish, so replies
  are Spanish unless the member explicitly asks for another language.
- Stored names are data, not copy: exercise, food, recipe, and routine names keep their
  stored spelling and are never translated.
- Numbers, dates, and units follow the member's locale and display preferences; compute
  values in code and format them with the `es-ES` rules in `DESIGN.md`.
- Assistant copy, degradation messages, and proposal summaries come from the same
  Spanish message catalog as the rest of the UI; none are hardcoded in prompts.

## Output contract

Ask for a strict JSON object, not free-form Markdown. Validate it server-side.

```text
{
  "reply": "short answer",
  "references": [{ "kind": "workout|meal|target|import", "id": "server id" }],
  "proposed_action": {
    "type": "log_meal|create_routine|adjust_nutrition_target",
    "payload": {}
  }
}
```

- `reply` is required, trimmed, non-empty, and length-capped.
- `references` are optional candidate IDs. The server resolves each one against
  the authorized dataset for this request, drops unknown or duplicate IDs, and caps
  the count.
- `proposed_action` is optional. The server rejects any type outside the three-item
  allowlist and reconstructs the payload from validated fields. The action is stored as
  a pending proposal; nothing is written until the member confirms.
- User-visible names, dates, numbers, and links are reconstructed from server data,
  never copied from the model.
- Model-supplied HTML, Markdown links, and external URLs are not rendered.
- Invalid JSON, wrong types, empty output, or an oversized response degrade safely.

## Input limits

Set and enforce these before calling the provider:

- Message length: 1–2000 characters after trimming.
- History: at most 10 turns, alternating user/assistant, starting with user and
  ending with assistant; each turn capped.
- Effective request body size: cap before parsing, not only via `Content-Length`.
- One in-flight request per conversation; ignore stale responses.
- Timeout: 30 s. No retries.

These are starting values; adjust only with a measured reason.

## Conversation state

- Conversations persist for 90 days from the last message and can be deleted by the
  member at any time. Account deletion removes them.
- Store the minimum, scope by member, and include conversations in export and account
  deletion.
- Expired conversations are hard-deleted with their message content; only an audit event
  that the conversation expired remains. A later legal review may revisit this before a
  public release.
- Never send failed turns as context. Keep only successful pairs.
- Re-fetch grounding data on every turn; earlier assistant answers are not a source
  of truth.

## Failure behavior

- Missing key, invalid key, quota, provider outage, malformed output, or timeout
  return a constant safe message and a machine-readable code.
- The rest of the screen stays usable. AI failure never blocks logging a workout,
  a meal, or a weigh-in.
- The UI announces errors accessibly and preserves the draft for manual resend.
- No raw provider text, request body, or stack trace reaches the client.

## Logging

Record operation, provider, model, latency, token counts, estimated cost, and
whether the result was accepted. Do not log raw health data, full prompts, or
completions by default. If debugging requires content, make it explicit, time-boxed,
and documented.
