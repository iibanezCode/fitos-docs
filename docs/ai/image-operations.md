# Image Operations

Status: reference pattern only. No image AI is in the FitOS MVP.

`ai-expert-project` used an image-edit call for virtual try-on. FitOS has no
equivalent feature, so the try-on flow is not imported. The reusable parts are the
call shape and the privacy rules around member images.

## Portable pattern

```text
1. Validate the file (type, size, dimensions) before any call.
2. Require explicit consent for this specific use.
3. Build a short prompt that states what to preserve.
4. Call the provider with an explicit timeout and no retries.
5. Validate the response: expected payload, decodable image, allowed MIME type.
6. Keep the result ephemeral unless the member explicitly saves it.
7. Delete temporary objects and never place images in public buckets.
```

Prompt rules:

- State the subject to preserve: same person, same background, same pose.
- State what must not be added: text, logos, other people.
- Keep the prompt deterministic and short. Do not let user text become instructions.

## Possible future uses

These are not committed features and must not expand the MVP:

- Meal photo estimation, always as a proposal for member review.
- Progress-photo comparison, computed locally or with deterministic image metrics.
- Form-check feedback, which carries injury risk and needs professional review.

If any of these is explored later, it needs its own spec, consent flow, retention
policy, and risk review.

## Privacy rules

- Member images are sensitive data. Store them only in private object storage with
  authorized, time-limited access.
- Do not use member images for training or evaluation without explicit consent.
- Do not log image bytes, data URLs, or signed URLs.
- Deleting an account deletes its images. Deleting a temporary operation deletes
  the object, not just the database row.
- Document retention per feature; "ephemeral" must mean actually discarded.

## What was rejected from the source

- The try-on upload component, API route, CSS, and tests.
- The garment prompt builder and catalog lookup.
- The data-URL-only result contract, which was fine for a demo but is not a storage
  policy for member data.
