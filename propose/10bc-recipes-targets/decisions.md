# Decisions: 10bc Recipes and daily targets

## Plan agreed with the product owner (2026-12-09)

Releases v0.1.0 to v0.3.1 are delivered. This propose covers stages 10b (recipes) and 10c (targets) of propose 10 in one propose and one deliver. Each decision was agreed one by one.

| # | Decision | Reason |
| --- | --- | --- |
| D01 | One propose and one deliver, REF `10bc-recipes-targets`, new spec modules REC (Recipes) and TGT (Targets). | Product owner's choice; NUT stays closed and is not modified. |
| D02 | Ingredients come only from the member's own manual foods. Quick entries and free-text ingredients are not allowed. Open Food Facts is 10d. | Keeps provenance; `nutricion-tab.md` forbids quick entries as ingredients. |
| D03 | Recipe lifecycle: create, read, edit, duplicate, delete. No archive. Names are unique per member ignoring case; duplicates are named `<name> (copia)`, then `(copia 2)`. | Product owner's choice. |
| D04 | Limits: 1 to 30 ingredients, servings above 0 and at most 100 with decimals, quantity above 0 in g, ml or servings, no repeated food. | Product owner's choice. |
| D05 | A recipe is always computed from the current foods of its ingredients, in code, from unrounded values. Editing a food updates the recipe; the entries already logged keep their snapshot. | Product owner's choice; deterministic calculation. |
| D06 | Deleting a food used by a recipe is rejected with 409 `food_in_recipe` listing the recipes. Entries still do not block a food deletion (D07 of 10a). | Avoids recipes with broken ingredients. |
| D07 | A recipe is logged by servings (decimals allowed) as an entry with a snapshot of the per-serving values and a reference to the recipe, `source: manual`, `unit: serving`. Editing or deleting the recipe never rewrites it. Logging by weight needs cooking yield, which is out of the MVP. | Product owner's choice. |
| D08 | The target is manual only, with kcal, protein, carbohydrates, fat and optional fiber, `source: self`. No professional proposals (13) and no Mifflin-St Jeor. | Product owner's choice. |
| D09 | A new target is effective from today in the member's timezone and ends the previous one; a target set again today replaces today's; past days keep the target they had; a day before the first target has none; a future day shows the target active today. | Product owner's choice; adherence uses the target of each day. |
| D10 | The target coherence warning fires when kcal differ more than 20 % from 4/4/9 and never blocks or corrects. | Same tolerance as D08 of 10a. |
| D11 | Día shows consumed against target and the remaining for kcal and each macro. An exceeded target is stated neutrally (`130 kcal por encima`), without error styling. Without a target it shows the consumed values and a discreet `Definir objetivo` link; no target is ever invented. An empty day with a target shows the remaining as the full target. Remaining fiber appears only when both target and totals have fiber. | Product owner's choice; `nutricion-tab.md` day view. |
| D12 | The assistant (AIA) is out of scope; reading recipes and targets, `find_exercise` by muscle group and `log_meal` with recipes are for a later propose. | Avoids reopening AIA and its code evidence. |
| D13 | Design gates: two concepts, Recetas (list and editor) and Objetivo with the Día summary. Other screens are drawn inside them. Recorded as an agreed deviation from the per-screen gate, as in D12 of 10a. | Time. |
| D14 | The NUT module got code evidence lines before this propose (`f1c2f68`) so it can be touched later. | Harness rule for closed modules. |
| D15 | Test links follow the conventions of D13 of 10a: backend `classname` `tests.test_<module>` and `name` `test_<title in snake case>`; web `classname` `tests/<file>` and `name` the title in snake case. Plans MUST create tests with exactly these names. | Lesson from v0.1.0. |

## Notes

- Case IDs are provisional (`REC-NEW-...`, `TGT-NEW-...`) and become permanent at freeze.
- The contract is `contracts/nutrition-api.md`, extended in `337f60c`.
- Design concepts go in `docs/design/concepts/10bc/` of `fitos-web` and are listed in `DESIGN.md` `designAssets.generatedConcepts`.
