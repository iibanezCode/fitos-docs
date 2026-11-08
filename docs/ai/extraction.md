# Structured Extraction

Status: reference pattern for AI recipe extraction and nutrition-target proposals.
File-based import and manual mapping do not require AI. AI extraction requires pro
access or an active coach benefit; it is not part of the free import allowance.

Extraction turns untrusted text into a proposed record. The model proposes; code
validates; the member confirms. Nothing extracted is written as fact without
review.

## Use cases in FitOS

- Read a synthetic Hevy/Strong-style export and map columns to sessions, exercises,
  sets, reps, and weights.
- Read a MyFitnessPal-style nutrition export and map rows to foods, quantities,
  units, and dates.
- Parse a free-text meal description into candidate foods and quantities.
- Draft a nutrition-target proposal for a nutritionist to review.
- Draft a routine from a trainer's description.

The model never invents the import file's schema, never selects a member, and never
commits a batch.

## Contract

Request a strict JSON schema with one object per proposed item:

```text
{
  "items": [
    {
      "sourceRow": 12,
      "kind": "food|exercise|set",
      "label": "raw label",
      "quantity": 150,
      "unit": "g",
      "occurredAt": "2026-03-04T08:15:00Z",
      "confidence": 0.82,
      "notes": "optional ambiguity"
    }
  ],
  "warnings": ["ambiguous unit", "unknown exercise"]
}
```

Validation rules:

- Parse JSON only; reject Markdown fences and prose around it.
- Enforce a maximum output size and a maximum item count.
- Validate every field type and enum. Reject unknown fields that could later be
  trusted.
- Quantities must be finite and non-negative. Units must come from an allowlist.
- Dates must parse and fall inside the batch's allowed range.
- `confidence` is advisory for review order, not a substitute for validation.
- Keep `sourceRow` so the review UI can point back to the original row.
- Drop invalid items into a rejected list with a reason; do not silently fix them.

## Anti-hallucination rules

- Nutrition values (calories, protein, carbs, fat, fiber) are computed from a
  food database or a deterministic formula. The model may extract a food name and
  quantity, not the nutrient totals.
- If the food is unknown, propose it as unmatched and let the member choose or
  create a manual food.
- Exercise names map to the exercise catalog. Unmatched names stay as free text for
  review, not as a new canonical exercise.
- Conversions between units use code and explicit factors. The model may suggest a
  unit but not perform arithmetic silently.
- Every imported record keeps provenance: source batch, original payload, parser
  version, and extraction confidence.

## Review and commit

- Show a review screen grouped by day or session, with accepted, rejected, and
  ambiguous items.
- Require explicit confirmation before commit.
- Commit is transactional per batch where possible.
- Batch revert restores the prior state and is audited.
- Editing an extracted value marks it as manually corrected in provenance.

## Failure behavior

- Provider failure degrades the import to manual mapping; the file is not lost.
- Malformed model output never yields a partial silent import. Show the failure and
  keep the batch in a retryable state.
- Timeouts are bounded. If the file is too large to process synchronously, reject
  it with a clear message rather than blocking the request.
- No automatic retries. A manual retry is a new operation and is logged as such.

## Tests

- Fixtures with known columns, units, and dates produce stable expected items.
- Malformed JSON, wrong types, oversized output, unknown units, negative
  quantities, and out-of-range dates are rejected safely.
- Nutrient totals are asserted against code, never against model text.
- A fake provider proves the contract. An optional live smoke test checks realism
  but is not required for CI.
