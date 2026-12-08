# Decisions: 10a Minimal nutrition

## Plan agreed with the product owner (2026-12-08)

The release v0.1.0 (propose 01) is delivered and on `develop`. The goal is a demonstrable chat plus AI-assisted training and nutrition processes as soon as possible, so the plan in `proposes.md` is cut. This propose is stage 10a of propose 10; it feeds the assistant in `12bc-ai-assistant-minimum`.

| # | Decision | Reason |
| --- | --- | --- |
| D01 | Scope is 10a only: manual foods, meal labels (four by default, at most eight, a label with entries cannot be removed), day view with totals, quick entry. Out: recipes (10b), targets (10c), Open Food Facts (10d), barcodes (10e), copy previous day. | The assistant needs meal data, not the rest. |
| D02 | Entries are snapshots; editing or deleting a food never rewrites history. Macros are computed in code. | `nutricion-tab.md` data rules. |
| D03 | REF is `10a-nutrition-minimum`, keeping the numbering of `proposes.md`. | A new number would collide with 02 to 09. |
| D04 | Nutrición is the fourth shell tab, covered by a new NUT case. NAV-R01 and NAV-001 to NAV-003 are not modified because the closed NAV module has no code evidence and the harness blocks changes to it; their text still says three tabs until a later cleanup. | Decision D05 of propose 01 ("Nutrición joins with propose 10"); product owner chose this on 2026-12-08. |
| D05 | Fiber is in: optional per food and quick entry, totaled only from entries that have it and marked partial; no fiber total, never zero, when none has it. | Product owner's choice; "missing is never zero". |
| D06 | Out of 10a: recent foods, duplicate warning, "Restablecer comidas". | Product owner's choice. |
| D07 | Deleting a food with entries is allowed; the entries keep their snapshot. | Product owner's choice. |
| D08 | The quick-entry coherence warning fires when kcal differ more than 20 % from 4/4/9. | Product owner's choice; the specification left the tolerance open. |
| D09 | An entry belongs to the local `date` the member chose; a date after today in the member's current timezone is read-only. | Keeps day totals free of timezone arithmetic. |
| D10 | First web task T01 stabilizes `tests/draft-start.test.tsx` (`the_sheet_traps_focus_and_cancels_without_mutating_the_draft`) and `tests/session-logger.test.tsx` (`loading empty error retry and failed autosave retain input with unload guard`), and pins Node 24 (`engines`, `.nvmrc`, a guard test that fails under an older Node). It has its own case and is a dependency of both web screen tasks. | In v0.1.0 both failed intermittently with the same code (attempts `ddcb6315b72a46fc` and `1903316ac1b14c4d`) on Node v22.23.5 while `fitos-web` requires `>=24` (EBADENGINE). A finding cannot be filed on an implemented task, so the fix is a task of this propose. |
| D11 | Node 24 is installed by the product owner in the environment that runs the web suite. `product.yaml` is not changed. Until then the guard makes the web suite fail by design. | Product owner's choice. |
| D12 | Design gates: reuse the shell patterns and require three concepts for the whole demo: Día, add food (this propose) and chat with an action card (12bc). Meal-label manager, manual food form and quick entry are drawn inside the add-food concept. Recorded as an agreed deviation from the per-screen gate in `proposes.md`. | Time. |
| D13 | Test links follow the real conventions: backend `classname` `tests.test_<module>` and `name` `test_<title in snake case>`; web `classname` `tests/<file>` and `name` the title in snake case. Names carry no case ID. Plans MUST create tests with exactly these names; a mismatch is resolved by review, not by editing links in a plan. | Lesson from v0.1.0, where 31 links had to be corrected. |
| D14 | Cases that tasks adapt later (`addresses`) must list every case of the adapted tasks across all modules. | Lesson from v0.1.0 (T12 missed the NAV cases). |

## Notes

- Case IDs are provisional (`NUT-NEW-...`) and become permanent at freeze.
- The Día and add-food concepts go in `docs/design/concepts/10a/` and are listed in `DESIGN.md` `designAssets.generatedConcepts`.
- Validation of the full agreement (points, tasks, contracts) runs at freeze. Nothing is frozen until the product owner accepts the scope explicitly.
