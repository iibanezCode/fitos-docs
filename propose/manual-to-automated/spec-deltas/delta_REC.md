# REC

## REC


#### REC-021 · Recetas and its editor work at three widths
- **Delta:** modified
- **Requirement:** REC-R04
- **Type:** Success
- **Given** a member with recipes
- **When** the member opens Recetas, its detail and the editor at 1280, 768 and 390 px in light and dark
- **Then** the layout follows the shell patterns, rows are stacked on mobile, the editor uses its step flow and nothing is clipped
- **Verification:** Web: Automated

#### REC-022 · The recipe screens have an accepted concept
- **Delta:** modified
- **Requirement:** REC-R05
- **Type:** Success
- **Given** the Recetas list and the recipe editor, each with its concept file
- **When** the concept is reviewed against the design gates
- **Then** it meets the gates, reuses the shell patterns and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Automated
