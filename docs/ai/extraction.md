# Structured Recipe Extraction

Status: reference pattern for AI recipe extraction and supervised assistant proposals.
File-based imports and manual mapping are deterministic and do not use AI. AI recipe
extraction requires pro access or an active coach benefit; it is not part of the free
import allowance.

Extraction turns untrusted text or documents into a proposed record. The model
proposes; code validates; the member confirms. Nothing extracted is written as fact
without review.

## Use cases in FitOS

- Extract a recipe from a PDF or image into ingredients, quantities, units, servings,
  and instructions.
- Extract a meal description from an assistant conversation into a proposed meal log.
- The assistant may propose creating a routine or adjusting a nutrition target; those
  proposals use the same validate-and-confirm contract.
- Imports are not an AI use case. Hevy/Strong/MyFitnessPal-style files use deterministic
  parsers and manual mapping.

## Input handling

- PDFs use text extraction first. If the extracted text is empty, too short, or visibly
  garbled, the same document falls back to multimodal input.
- Photos and scanned documents go directly to multimodal input; OCR is not a separate
  required pipeline.
- The source file is never sent to the model together with member identity or unrelated
  data. Only the document content and the extraction instructions are sent.
- If the document exceeds the size or time limit, reject it before the provider call with
  a clear message; do not process it partially.

The model never invents ingredients, quantities, or nutrient totals, never selects a
member, and never commits a write.

## Contract

Request a strict JSON schema with one object per proposed item:

```text
{
  "items": [
    {
      "sourceRef": "page 2, line 4",
      "kind": "ingredient|instruction|meal_item",
      "label": "raw label",
      "quantity": 150,
      "unit": "g",
      "confidence": 0.82,
      "notes": "optional ambiguity"
    }
  ],
  "warnings": ["ambiguous unit", "unknown ingredient"]
}
```

Validation rules:

- Parse JSON only; reject Markdown fences and prose around it.
- Enforce a maximum output size and a maximum item count.
- Validate every field type and enum. Reject unknown fields that could later be
  trusted.
- Quantities must be finite and non-negative. Units must come from an allowlist.
- `confidence` is per extracted field, on a 0–1 scale, and is advisory for review order,
  not a substitute for validation.
- A field below 0.8 is highlighted and requires explicit confirmation in the review
  screen.
- Confirmation is blocked when a required field is below 0.5; the member must correct it
  or discard the extraction.
- Keep `sourceRef` so the review UI can point back to the original page or line.
- Drop invalid items into a rejected list with a reason; do not silently fix them.

## Anti-hallucination rules

- Nutrition values (calories, protein, carbs, fat, fiber) are computed from a food
  database or a deterministic formula after confirmation. The model may extract a food
  name and quantity, not the nutrient totals.
- If an ingredient is unknown, propose it as unmatched and let the member choose or
  create a manual food.
- Conversions between units use code and explicit factors. The model may suggest a
  unit but not perform arithmetic silently.
- Every extracted record keeps provenance: source document, original text, model
  output, and confidence.
- The assistant never invents nutrients, weights, sessions, or targets.

## Review and commit

- Show a review screen for the recipe or the assistant proposal, with accepted,
  rejected, and ambiguous items.
- For a recipe, require explicit confirmation before the recipe is created.
- For an assistant proposal, `Revisar` opens the owning screen prefilled; the save
  there is the acceptance.
- Editing an extracted value marks it as manually corrected in provenance.
- Nothing is written before confirmation.

## Failure behavior

- Provider failure leaves the source document or conversation untouched; the member
  can retry or enter the recipe manually.
- Malformed model output never yields a partial silent recipe or proposal. Show the
  failure and keep the source in a retryable state.
- Timeouts are bounded. If the document is too large to process synchronously, reject
  it with a clear message rather than blocking the request.
- No automatic retries. A manual retry is a new operation and is logged as such.

## Tests

- Fixtures with known recipe documents produce stable expected items.
- Malformed JSON, wrong types, oversized output, unknown units, negative quantities,
  and out-of-range values are rejected safely.
- Nutrient totals are asserted against code, never against model text.
- A fake provider proves the contract. An optional live smoke test checks realism but
  is not required for CI.
- Import parsing tests are separate and deterministic; they never call the provider.
