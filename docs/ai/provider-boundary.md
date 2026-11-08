# Provider Boundary

Status: reference contract for the future `modules/ai` backend.

The provider boundary is the only place that knows about the inference vendor. It
reads configuration, creates the client lazily, runs one operation, and translates
failures into a typed, safe result. Routes and domain services never construct a
client or read the API key directly.

## Configuration

Configuration is parsed once per operation from the process environment. Missing
or malformed values never crash the app.

Rules:

- `baseUrl` defaults to the DevExpert Inference URL. It must be an absolute
  `http` or `https` URL, with a hostname, and without credentials, query, or
  fragment. Trailing slashes are removed.
- Model names are opaque strings. Reject values containing control characters or
  whitespace and fall back to the default.
- An API key counts as present only when it is non-empty after trimming.
- Configuration status is one of `ready`, `missing_api_key`, or
  `invalid_configuration`.
- The public configuration object contains `baseUrl`, `models`, `hasApiKey`, and
  `status`. It never contains the key.
- The client is created lazily and cached per `(apiKey, baseUrl)`. If either
  changes, the old client is dropped.

## Result contract

Every AI operation returns a discriminated result:

```text
ok: true  -> { value }
ok: false -> { degraded: true, code, message }
```

`code` is one of:

| Code | Meaning | Typical cause |
| --- | --- | --- |
| `missing_api_key` | AI is not configured. | No `DEVEXPERT_API_KEY`. |
| `quota_exhausted` | Weekly quota is exhausted. | HTTP 429, `insufficient_quota`, `rate_limit_exceeded`. |
| `invalid_api_key` | Credentials rejected. | HTTP 401 or 403. |
| `provider_unavailable` | Temporary provider or network failure. | HTTP 5xx, 408, DNS, reset, timeout, socket errors. |
| `invalid_configuration` | Bad URL, model, or config error. | Invalid base URL or model-not-found style errors. |
| `provider_error` | Any other failure. | Malformed response, unclassified error. |

The user-facing message for each code is constant and safe. Raw provider errors,
stack traces, request bodies, and headers are never returned to the client.

## Execution rules

- `maxRetries: 0` (or the SDK equivalent). Retries hide quota consumption and
  multiply latency.
- An explicit timeout per operation: 30 s for chat, 60 s for image work, shorter
  for small structured extraction if measured.
- The operation receives the client and the resolved model map. Domain services
  choose the model tier by name, never by hard-coded model ID.
- Missing key or invalid configuration returns a degradation before any network
  call.
- Failures never throw out of the boundary; they return `ok: false`.
- The boundary is server-only. It must not be imported by client bundles.

## Python port shape

This is a shape, not final code. Keep it small and typed.

```python
class AiDegradation(str, Enum):
    missing_api_key = "missing_api_key"
    quota_exhausted = "quota_exhausted"
    invalid_api_key = "invalid_api_key"
    provider_unavailable = "provider_unavailable"
    invalid_configuration = "invalid_configuration"
    provider_error = "provider_error"

@dataclass(frozen=True)
class AiConfig:
    base_url: str
    models: AiModels
    has_api_key: bool
    status: Literal["ready", "missing_api_key", "invalid_configuration"]

@dataclass(frozen=True)
class AiFailure:
    degraded: Literal[True]
    code: AiDegradation
    message: str

AiResult = Ok[T] | AiFailure
```

Implementation notes:

- Prefer the official OpenAI Python SDK with `base_url` and `max_retries=0`, since
  the gateway is OpenAI-compatible. Keep the SDK behind the adapter so swapping
  providers changes one module.
- Classify errors by HTTP status first, then by error code, then by network text.
  Keep the classification in one tested function.
- Use a module-level factory that accepts an environment mapping, so tests inject
  a fake env without touching the real process environment.
- Keep the degradation messages in one dictionary. They are user-visible copy and
  should be translatable through the i18n catalog later.

## What not to import

- The TypeScript `OpenAI` client, `server-only` import, and `AiOperation` callback
  shape are framework-specific.
- The e-commerce alias exports (`provider`, `run`, `createProvider`) are not
  needed; one explicit `AiProvider.run()` entry point is enough.
- Any route-level error mapping tied to e-commerce HTTP responses.
