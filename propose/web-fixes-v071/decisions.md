# Decisions: web-fixes-v071 Spanish number format and progression line

## Plan agreed with the product owner (2026-12-11)

Release v0.7.0 is delivered. This propose fixes three findings of its manual delivery in one web task. Each decision was agreed one by one.

| # | Decision | Reason |
| --- | --- | --- |
| D01 | One propose and one deliver, REF `web-fixes-v071`, one task in `fitos-web`. No backend, infra or contract change. | Product owner's choice; the three fixes are web-only. |
| D02 | One shared formatter for every weight and volume the web shows in kg or lb: `formatWeight` in `app/account/units.ts` is corrected and the other screens use it. New requirement ACC-R05 in the ACC module. | Product owner's choice; the defect came from `Number(x.toFixed(1))`, which prints a decimal point, and the same function feeds history, week summary, records and volume. |
| D03 | Spanish format: comma as decimal separator, at most one decimal, dot as thousands separator from five digits (`Intl.NumberFormat('es-ES')` defaults): 83,8 kg, 5837 kg, 16.716 kg, 29.961,3 kg. | Product owner's choice; it matches the axes of the current charts. The assistant `formatFigure` always groups and is out of scope. |
| D04 | The exercise progression is drawn as a line through its points in date order, together with the points. TRP-R04 is modified. | Product owner's choice; the weight chart already has its line and the progression showed only dots. |
| D05 | The `manifest.json` of the 08ab concepts in `fitos-web` records the acceptance by the product owner on 2026-12-10 and stops saying that it is pending; a case checks it (NAV-NEW). `DESIGN.md` already lists both concepts (`072451d`). | Product owner's choice; closes the stale wording found in v0.7.0. |
| D06 | TRP is a closed module that this propose modifies, so its requirements got code evidence first, in `db6a4ee`. BDY, which is not modified, stays without evidence. | Harness rule for closed modules, as in D14 of 10bc. |
| D07 | Test links: web `classname` `tests/acc.test.ts`, `tests/trp.test.tsx` and `tests/design-gates.test.ts`, and `name` the title in snake case. Existing tests that assert the old strings change with the formatter. | D15 of 10bc. |

## Notes

- Case IDs were provisional and are now permanent: ACC-014 (formatter rules), ACC-015 (every screen), TRP-021 (progression line) and NAV-017 (accepted manifest). New requirement ACC-R05; modified item TRP-R04.
- The task must not change what the backend returns: numbers stay in kg with their decimals, only the presentation changes.
