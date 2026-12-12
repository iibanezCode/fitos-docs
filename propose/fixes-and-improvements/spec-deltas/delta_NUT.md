# NUT — Nutrition

## NUT

### NUT-R08 · Prefilled nutrient values use the app format
- **Delta:** new
- **Statement:** A food form prefilled from another source, such as an Open Food Facts copy, MUST show every nutrient value rounded to at most one decimal and with the decimal comma, never the raw float of the source.

#### NUT-030 · The Open Food Facts copy shows rounded values
- **Delta:** new
- **Requirement:** NUT-R08
- **Type:** Success
- **Given** an Open Food Facts product with protein 6.300000190734863 g per 100 g
- **When** the member opens the copy form
- **Then** the protein field shows «6,3» and the other macros show at most one decimal, and saving without edits stores 6.3
- **Verification:** Web: Automated
