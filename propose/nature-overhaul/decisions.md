# nature-overhaul — decisions

Scope agreed with the product owner on 2026-12-12 and 2026-12-13. The working record, with the mockups and the measured palette, is in the workspace folder `assets/design-overhaul-inventario/` (`DECISIONES.md`, `INVENTARIO.md`, `PALETA-CONTRASTES.md`, `maquetas/`).

| ID | Decision | Source |
| --- | --- | --- |
| D01 | One DESIGN.md v3.0 entry covers the wood/charcoal palette, Fraunces + Figtree, the carved/raised depth system, the logo and the shared component layer; Design Decisions 1, 3 and 6 are rewritten. DESIGN.md, the progress contract and the product docs are written before freezing. | Product owner (decisions 1, G13). |
| D02 | Theme: `light|dark`, light by default, no automatic mode; the last choice in a cookie read before hydration; public screens respect it. No backend or contract change. NAV-R05 is rewritten. | Product owner (decision 2). |
| D03 | Fonts through `next/font/google` as `--font-fraunces` and `--font-figtree`; Geist and Newsreader retired. | Product owner (decision 3). |
| D04 | Theme-dependent tokens (colors, shadows, scrim) in `tokens.css`, theme-independent ones in `scale.css`; `tokens.test.ts` gains same-depth-tokens-in-both-themes without changing the 24 roles. Palette as measured (84 pairs, no failures). | Product owner (decisions 4, 17). |
| D05 | Shared layer `app/ui/` with `ui.css`; one Dialog on native `<dialog>` + `showModal()` with an `open` fallback for jsdom, still emitting `aria-modal` and `.community-sheet::backdrop` while those tests stand. | Product owner (decisions 5, 6). |
| D06 | The eighteen style and markup tests move to one rule-parsing helper before any CSS is reformatted; new and migrated CSS has one declaration per line. | Product owner (decision 6). |
| D07 | The 35 existing concepts inherit the tokens; only the nine of 01 move to the new font variables. New concepts live in `concepts/nature-overhaul/`, built from the accepted mockups in the task of each screen. | Product owner (decisions 7, G11a). |
| D08 | Identity: growth-ring logo; favicon is a Fraunces F on a sage square (the ring is illegible at 16 px); apple touch icon from the app icon; theme color per theme; no manifest. | Product owner (decisions 8, G6). |
| D09 | Error pages in Next and a static Caddy page for 502/503; `/` keeps answering 200. | Product owner (decision 9). |
| D10 | Weight goal enters this propose in BDY: one optional goal without history, set only with at least one measurement, start taken from the latest weight and kept when the goal changes; the server computes remaining, progress and reached. This reverses the exclusion in `progreso-tab.md`; projections, predictions and expected-progress bands stay out. | Product owner (G1, G12, confirmed after the exclusion was pointed out). |
| D11 | Hoy adds only data that exists: weekly ring, Nutrición card from `GET /nutrition/day`, weight sparkline and the goal. No next-session card. | Product owner (G2). |
| D12 | Charts: value on hover, touch and keys and the entry animation are in; the range selector stays in 08c (08ab D06, fixed API windows). | Product owner (G3). |
| D13 | Bugs in scope: assistant proposal card in dark, `--status-error`, and the SessionGuard that unmounts the shell. Archiving a routine without confirmation is specified behaviour (RTN) and stays. | Product owner (G4). |
| D14 | Name `nature-overhaul`, release v0.10.0, one delivery; the pause after Hoy (end of sprint `foundations-and-hoy`) is a review, not a release. | Product owner (G7, decision 13). |
| D15 | Chat: open at the latest message, fixed composer, Enter to send with auto height, Descartar with ConfirmDialog. No streaming or suggestions. | Product owner (G8, decision 15). |
| D16 | Screens with their own work: session and cardio loggers with the timer, Añadir alimento (tabs and segmented modes, scanner sheet), auth and onboarding. Celebrations are out. | Product owner (G9). |
| D17 | `/app/design` in production, signed-in only, unlisted and noindex. The consistency test generates its exceptions list in T04 and each entry names the task that removes it. | Product owner (G10, decision 16). |
| D18 | The demo seed sets a goal whose start is the first seeded weight. | Product owner (G11b). |
| D19 | Progreso desktop, the goal sheet, the new Hoy content and the error pages were drawn and accepted as mockups before freezing; the only pause during delivery is after Hoy. | Product owner (G5, G11c, G12). |
| D20 | Cerrar sesión moves to the end of Ajustes only. | Product owner (G14). |
| D21 | The goal belongs to the member's data (export of propose 15, removal with the member's data), as CAR-R06 does for cardio. | Drafting default on the existing rule. |
| D22 | Tasks are chained one at a time in fitos-web (T01–T14); the backend goal and the Caddy page come first by priority. ACC is unchanged: ACC-R03 still holds the saved theme. | Drafting default. |
| D23 | Planning note for fitos-web T03: `app/design/tokens.css` still has the `@media (prefers-color-scheme: dark) :root:not(.light)` block, which contradicts NAV-R05 (no automatic mode); with the pre-hydration script it never applies. T03 removes it and updates the `design-gates` test that pins the three-block structure, keeping NAV-011 and NAV-050 green. | Found after freezing (2026-12-13); agreed with the product owner. |

Out of scope: emails (plain text), a web manifest, professional views, assistant streaming or suggestions, the range selector (08c), a next-session card, celebrations, goal projections, and the earlier backlog (HIS-022, NAV-010 for 12bc, the `_map.yaml` pins).
