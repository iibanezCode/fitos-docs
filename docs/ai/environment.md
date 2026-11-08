# AI Environment Contract

Status: reference contract for the future backend and `.env.example`.

The names come from `ai-expert-project`. The values below document the available
DevExpert Inference gateway, which is the reference default. The adapter remains
provider-agnostic: a different OpenAI-compatible provider only changes these values.

## Variables

| Variable | Required | Default | Notes |
| --- | --- | --- | --- |
| `DEVEXPERT_API_KEY` | No | — | Personal key. Without it, AI surfaces degrade to `missing_api_key`; the rest of FitOS works. |
| `DEVEXPERT_BASE_URL` | No | `https://inference.devexpert.io/v1` | Must be an absolute HTTP(S) URL without credentials, query, or fragment. |
| `DEVEXPERT_CHAT_MODEL` | No | `chat` | Default conversational and extraction model. |
| `DEVEXPERT_CHAT_PRO_MODEL` | No | `chat-pro` | Reserved for harder reasoning; not the default for routine calls. |
| `DEVEXPERT_IMAGE_MODEL` | No | `image-edit` | Image editing/analysis operations. |
| `DEVEXPERT_EMBEDDING_MODEL` | No | `embedding` | Only if semantic retrieval is introduced later. Not used in the MVP. |

## Behavior

- The app builds and starts without any AI variable.
- `ready` requires a valid configuration and a non-empty key.
- A malformed URL or model produces `invalid_configuration` and a safe message.
- HTTP 429 means the weekly quota is exhausted, not a transient rate limit. Do not
  retry automatically; tell the member to try later.
- 401/403 means the key is invalid and needs operator action.
- 5xx, 408, DNS, reset, and timeout are temporary; surface the standard
  `provider_unavailable` message.
- Keys are read only in the backend. Do not expose them through Next.js public
  environment variables (`NEXT_PUBLIC_*`), API responses, logs, or error tracking.

## Local setup

When implementation starts, add `.env.example` at the repository root with
non-secret placeholders and a short comment per variable. `.env` stays untracked.

```dotenv
# AI is optional; leave the key empty to run without AI features.
DEVEXPERT_API_KEY=
DEVEXPERT_BASE_URL=https://inference.devexpert.io/v1
DEVEXPERT_CHAT_MODEL=chat
DEVEXPERT_CHAT_PRO_MODEL=chat-pro
DEVEXPERT_IMAGE_MODEL=image-edit
DEVEXPERT_EMBEDDING_MODEL=embedding
```

Docker Compose should pass these to the backend service only. The web service does
not need them.

## Verification without a key

- Unit tests inject a fake environment and a fake client. They assert that no
  provider call happens when the key is missing.
- One opt-in smoke test may use a real key. It is never required for CI and must
  not print the key or raw responses.
- Document which path ran: fake provider, local OpenAI-compatible mock, or live
  gateway. Never claim semantic quality from mocks.
