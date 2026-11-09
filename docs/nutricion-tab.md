# Nutrición Tab: Content Model

Status: settled for implementation. This defines what the **Nutrición** tab contains and how
intake is logged. It follows the same method as `docs/hoy-dashboard.md` and
`docs/entreno-tab.md`: proven tracker patterns first, then an explicit MVP cut.

## Purpose and constraint

Nutrición is where the member logs intake and understands it against a target.

- Search Open Food Facts and create manual foods.
- Log foods, recipes, or a quick entry into a day.
- Define the meal sections used across days, with custom names and order.
- Create recipes with ingredients and deterministic nutrients.
- Scan a barcode with the phone camera, or type it when the camera is unavailable.
- Set a daily target, or accept a nutritionist proposal.
- Review the day and recent days.
- Import nutrition history with provenance.

Hard constraints:

- Deterministic calculation only. The app never invents calories or macros.
- Calories, protein, carbohydrates, and fat are the required macros. Fiber is optional
  when the source provides it. Full micronutrient analysis is out of the MVP.
- No water, fasting, habits, meal plans, diet generation, or health scores.
- No photo calorie estimation. With pro access, the assistant may extract a recipe
  from a document; the member reviews it and the nutrients are calculated in code.
- No adaptive expenditure or coached targets. A target is self-set or proposed by a
  nutritionist and accepted by the member.
- Imported meals are editable but keep their source badge and provenance, matching the
  training rule. Reverting a batch preserves locally edited entries and reports them.

## Jobs

1. "I ate this; I want to log it in seconds."
2. "I cook this often; I want to log the recipe once and reuse it."
3. "How many calories and macros do I have left today?"
4. "What did I eat yesterday, and can I repeat it?"
5. "My nutritionist proposed a target; I want to review and accept it."
6. "I imported nutrition history; I want it to count without pretending it is manual."

## Cross-app patterns

| App | Relevant pattern | Take | Avoid |
| --- | --- | --- | --- |
| MyFitnessPal | Diary grouped by meal, food search, barcode, recipes, recent foods, daily totals. | Meal-grouped diary, recent foods, fast add flow. | Streaks, community feed, aggressive upselling, quick add as the default path. |
| Cronometer | Precise food detail, serving units, micronutrients, recipe builder. | Clear serving math, per-100 g basis, recipe ingredient calculation. | Micronutrient dashboards, supplement tracking, clinical framing. |
| MacroFactor | Adaptive expenditure, coached targets, trend-weighted weight. | Weekly adherence view and a calm target presentation. | Adaptive TDEE, algorithmic coaching, expense of a full nutrition coach. |
| Lose It! | One-screen daily budget, barcode, simple meal sections. | A single legible daily summary with remaining calories. | Gamification and premium prompts. |
| Yazio | Fasting timer, water, habits, recipes. | Clean recipe cards. | Fasting, water, habit scores. |
| Lifesum | Meal plans, health score, habit coaching. | Simple meal imagery and portion clarity. | Meal plans, scores, coaching. |
| FatSecret | Large food database, community. | Search result clarity. | Community, challenges. |

Filter: if a pattern requires a health score, adaptive algorithm, meal plan, or a
micronutrient model, it is not in the MVP.

## Tab structure

```text
┌ Nutrición ───────────────────────────────────────────────────────────┐
│ Día            Recetas            Objetivo                            │
├ L   M   X   J   V   S   D        (date strip, today selected)        │
│ 1.680 / 2.400 kcal        P 120/160 · C 180/240 · G 55/80            │
├ Desayuno ─────────────────────────────────────────────── + Añadir ───┤
│ Avena con leche            320 kcal   P 14 · C 45 · G 9              │
│ Café con leche              45 kcal   P 2 · C 4 · G 2                │
├ Comida ───────────────────────────────────────────────── + Añadir ───┤
│ Pollo con arroz            640 kcal   P 48 · C 70 · G 14             │
├ Cena ─────────────────────────────────────────────────── + Añadir ───┤
│ Sin registros todavía                                                │
├ Snacks ───────────────────────────────────────────────── + Añadir ───┤
│ Yogur natural              120 kcal   P 10 · C 8 · G 4               │
└──────────────────────────────────────────────────────────────────────┘
```

Segments:

- **Día** (default): date strip, energy and macro summary, meals for the selected date.
- **Recetas**: recipe list, detail, and editor entry point.
- **Objetivo**: active target, source, history, and accept/override/reject for a
  professional proposal.

Secondary screens:

- Food search (Open Food Facts and manual foods), recent foods, barcode scan.
- Food detail with source, basis quantity, and nutrients.
- Add-food flow: quantity, unit, and meal.
- Quick entry: macros without a food or recipe.
- Meal label manager: rename, reorder, add, remove.
- Recipe editor: ingredients, servings, review.
- Target editor and target history.
- Import nutrition entry point.

### Nutrición home modules

| # | Module | Question | Content | Navigation |
| --- | --- | --- | --- | --- |
| 1 | Date strip | Which day am I looking at? | 7 days around the selected date, today highlighted, calendar for older dates | Date change |
| 2 | Daily summary | How much have I consumed and what is left? | kcal consumed/target, protein, carbs, fat, optional fiber | Target detail if no target |
| 3 | Meal sections | What did I eat, by meal? | Meal name, entries, per-entry kcal and macros, add action | Food entry detail |
| 4 | Add actions | How do I log something? | Search food, recent food, recipe, barcode, quick entry | Add-food flow |
| 5 | Day context | Is this day complete or unusual? | Imported badge, estimated values, missing target | Importar or target detail |
| 6 | Empty state | What if nothing is logged? | Explanation plus search, recipe, and import routes | Add-food, Recetas, Importar |

The daily summary is the only pinned module. Meal sections scroll under it. The date
strip stays visible when scrolling; it is not a carousel that hides today.

## Screens

### 1. Day view

- Date strip: previous 7 days plus the selected date; a calendar control for older
  dates. Future dates are read-only and visibly marked.
- Summary: consumed vs target for kcal and each macro. If no target exists, show
  consumed values with a quiet "Definir objetivo" link, never a fake target.
- Meal sections use the member's meal labels, defaulting to Desayuno, Comida, Cena, and
  Snacks. The member can rename, reorder, add, or remove labels.
- A meal label with entries cannot be removed without moving or deleting those entries.
- Each entry: food, recipe, or quick entry name, quantity, kcal, protein, carbs, fat,
  source badge if imported or estimated.
- Tap an entry to view detail, edit quantity, move to another meal, or delete.
- Add action per meal preselects that meal in the add-food flow and offers search,
  recent, recipe, barcode, and quick entry.
- A visible "Copiar día anterior" action when the previous day has entries.
- An "Editar comidas" action opens the meal-label manager.
- No horizontal tables. On desktop, the summary can sit in a right column.

### 2. Food search

- Search by name or brand; barcode lookup by camera scan with a typed fallback.
- Tabs or filters: Open Food Facts, my foods, recent. There is no favorites flag in the
  MVP; recency covers the common case.
- Result row: name, brand, kcal per 100 g/ml, serving info when present, source.
- Incomplete or suspicious Open Food Facts data is labeled; the member can correct it
  by creating a manual food from the result.
- Create manual food entry point is always visible.
- Empty search state explains spelling, barcode, and manual creation.
- Camera scanning requests permission, explains why, and falls back to manual typing
  when permission is denied, the device has no camera, or the code cannot be read.
- Decoding happens on the device. Only the barcode digits are sent to the server; no
  camera frame or photo is uploaded or retained.
- The secure-context requirement is a browser rule for camera access, not a data-upload
  choice: even when only the digits leave the phone, the browser still needs HTTPS or
  localhost to open the camera. Document a trusted local HTTPS path (for example
  mkcert) for phone demos and keep typed-code entry as the fallback. There is no
  photo-through-file-picker pipeline in the MVP.

### 3. Food detail

- Name, brand, source, and attribution for Open Food Facts.
- Basis: per 100 g or 100 ml, plus optional serving size.
- Required macros: kcal, protein, carbs, fat. Fiber when available.
- Member-created foods are editable; Open Food Facts values are not edited in place.
  The member can create a corrected local copy.
- "Añadir al día" opens the quantity and meal sheet.

### 4. Add-food flow

- Quantity with unit: grams, milliliters, or servings when the food defines one.
- Meal selector, defaulted from the entry point.
- Date is inherited from the day view and shown, so backdating is explicit.
- Live preview of kcal and macros before confirming.
- Confirm logs a snapshot; later food edits do not rewrite it.
- Duplicate add is allowed but flagged in review if the same food and quantity were
  logged in the same meal within a few minutes.

### 5. Quick entry

- Label (optional), kcal, protein, carbs, fat, optional fiber, meal, and date.
- Used when the member knows the numbers but has no food or recipe to select.
- Clearly badged as "Entrada rápida"; it carries no food, barcode, or import
  provenance.
- Cannot be used as a recipe ingredient and cannot be converted into a food
  automatically.
- Editable and deletable like any other entry.
- Validation: kcal and the three required macros must be non-negative; kcal must be
  greater than zero. A coherence warning appears when macros and kcal diverge, but the
  member can still save.

### 6. Meal labels

- Default labels: Desayuno, Comida, Cena, Snacks.
- Rename, reorder, add, and remove labels.
- A label with entries cannot be removed until its entries are moved or deleted.
- Changes apply to all dates; existing entries regroup under the current label.
- "Restablecer comidas" restores the default four labels.
- Maximum eight labels in the MVP.

### 7. Recipe list and detail

Routes: `/app/nutricion/recetas` for the list and `/app/nutricion/recetas/[id]` for
detail.

- List: name, servings, kcal per serving, last cooked or logged, source.
- Detail: per-serving kcal and macros, ingredient list with quantities, servings,
  total batch values, and a "Registrar" action.
- Recipe source: member-created or AI-extracted and confirmed.
- Recipe actions: edit, duplicate, archive, delete. Deleting a recipe does not delete
  already logged meals; their snapshots remain.

### 8. Recipe editor

Routes: `/app/nutricion/recetas/nueva` for a new recipe and
`/app/nutricion/recetas/[id]/editar` for an existing one.

- Name, servings produced, ingredient list.
- Add ingredient through food search or manual food; quantity and unit.
- Per-ingredient contribution and total batch values, then per-serving values.
- Nutrients are recalculated deterministically when an ingredient changes.
- If an ingredient has missing required macros, the recipe cannot be saved until it is
  resolved or replaced.
- Review step before saving. AI-extracted recipes arrive here prefilled with confidence
  flags.
- Cooking loss, raw vs cooked conversions, and yield factors are out of the MVP.

### 9. Target

- Active target: kcal, protein, carbs, fat, optional fiber, source (self-set or
  nutritionist-proposed), effective date.
- History: previous targets with dates; adherence in Progreso uses the target active on
  each day.
- Self-set: create or override immediately.
- Professional proposal: preview, accept, reject, or override. The member's value wins. On
  override, show "Has ajustado el objetivo propuesto. Tu profesional verá el objetivo
  final, no los cambios intermedios."
- Manual values only in the MVP. No Mifflin–St Jeor or activity-factor calculation.
- Validation keeps macros coherent with kcal; the app shows a warning, not a silent
  correction.

### 10. Empty states

- No entries for the day: "Aún no hay comidas" with **Buscar alimento** as the primary
  action and **Crear receta** / **Importar nutrición** as secondary links.
- No recipes: explain recipe creation and offer the editor.
- No target: show consumed values and a quiet target link.
- No imported nutrition: normal; imports are optional.

## Data rules

- **Day totals:** sum of non-deleted entries for the selected date in the member's
  timezone. Future dates are read-only.
- **Snapshots:** each logged entry stores kcal and macro values at logging time. Food,
  recipe, and target edits never rewrite history.
- **Serving math:** entry quantity × per-unit values, computed from unrounded values and
  rounded only for display. Totals stay stable across views.
- **Display rounding:** kcal as whole numbers; protein, carbs, and fat to one decimal with
  a Spanish comma. Never show a fake decimal precision beyond that.
- **Copy previous day:** copies food, recipe, and quick entries with their logged
  snapshots. It never copies the target, notes, or the selected date.
- **Calories vs macros:** kcal is the primary energy value; macros are stored
  separately. If kcal and 4/4/9 diverge beyond a tolerance, flag it on the food or
  recipe but do not auto-correct.
- **Required values:** kcal, protein, carbs, and fat are required to log a food. Fiber
  is optional. Missing required values block the add flow with a clear explanation.
- **Source:** every entry and food carries `manual`, `manual_quick`,
  `open_food_facts`, `import`, or `ai_extracted_confirmed`. Imported and estimated
  values are never shown as manual, and quick entries are always badged.
- **Quick entries:** stored as inline macros with no food or recipe reference. They
  count toward day totals and targets but cannot be used as recipe ingredients.
- **Meal labels:** stored per member, ordered, and shared across dates. Entries
  reference a label, so renaming regroups history; removing a label requires moving or
  deleting its entries. Eight labels maximum.
- **Duplicates:** same food, quantity, meal, and a close timestamp are flagged, not
  silently blocked.
- **Deletion:** deleting an entry recalculates the day. Deleting a recipe leaves logged
  snapshots intact.
- **Target adherence:** Progreso compares each day to the target active that day.
- **Edited imports:** an imported meal keeps its source badge after editing. Revert
  preserves edited records and reports them.
- **Tags:** no allergens, diet labels, or health scores in the MVP.

## Mobile behavior

- Segments **Día / Recetas / Objetivo** sit directly under the page title. The date strip
  belongs to Día and never appears above the segments or at the bottom beside the tab
  bar.
- Date strip horizontally scrollable but with today always reachable; no hidden
  selected day.
- Daily summary remains visible while scrolling the meal list, collapsing to one line.
- Add action per meal is a 44 px target. The single global add action is a floating
  action above the bottom bar, hidden while the keyboard is open; it never moves into
  the top bar.
- Food search is a full-screen route.
- Quantity and meal selection use a bottom sheet with a numeric keypad.
- Recipe editor uses a step flow: ingredients, servings, review.
- Entries are stacked rows, never a table.
- Keep the keyboard from covering the confirm action.

## States and errors

- Loading skeletons match the meal layout.
- Empty, error, and offline states explain what is saved.
- Open Food Facts unavailable: search still works for manual and recent foods, with a
  clear message.
- Partial nutrient data: the food can be viewed but not logged until required macros
  exist or a manual food is created.
- Deleted or reverted entries disappear from the day; the detail shows a clear
  "no disponible" state.

## Out of scope

- Water, fasting, habits, nutrition streaks or gamification, and health scores.
- Meal plans, diet generation, menu optimization, and grocery lists.
- Photo-based calorie estimation.
- Micronutrient dashboards and supplement tracking.
- Adaptive expenditure, metabolic adaptation, and coached targets.
- Allergen filtering, diet labels, and medical claims.
- Restaurant menus, delivery integration, and social sharing of food.
- Cooking yield, raw-to-cooked conversion, and recipe cost.
- Free-text quick entries in recipes or as a substitute for food provenance.
- Camera scanning on desktop; desktop uses typed barcode only unless a webcam flow is
  explicitly added later.

## Decisions

Confirmed:

- Segments: Día, Recetas, Objetivo.
- Macros: kcal, protein, carbs, fat; fiber shown only when the food has it.
- Deterministic calculation; no AI-invented nutrients.
- Manual targets only; professional proposals are accepted, overridden, or rejected by
  the member.
- Imported nutrition keeps provenance and is editable under the same revert rules as
  training.
- **Meals:** customizable labels shared across dates, defaulting to Desayuno, Comida,
  Cena, and Snacks; up to eight, reorderable, renameable.
- **Barcode:** camera scanning on mobile with typed-code fallback; trusted local HTTPS
  documented for phone demos, and no photo-upload pipeline.
- **Convenience:** copy previous day (entries with snapshots) and recent foods. No
  favorites flag in the MVP.
- **Quick entry:** free-text kcal and macros, always labeled as an entry without food
  provenance; kcal must be positive, macros non-negative, and coherence warnings do not
  block saving.
- **Display rounding:** kcal whole numbers; macros one decimal with a Spanish comma.
- **Duplicates:** flagged by food, quantity, meal, and a close timestamp; never blocked.

Resolved details:

1. **Favorites:** resolved. No favorites flag in the MVP; recent foods and recent recipes
   only.
2. **Fiber:** resolved. Show it when the food has it; never render an empty row or a fake
   zero.
3. **Rounding:** resolved. kcal as whole numbers; protein, carbs, and fat to one decimal
   with a Spanish comma, computed from unrounded values.
4. **Copy behavior:** resolved. Copy food, recipe, and quick entries with their snapshots;
   never copy the target, notes, or the selected date.
5. **Camera environment:** resolved. Document a trusted local HTTPS path for phone demos,
   keep typed-code entry as the fallback, and do not add a photo file-picker pipeline.
6. **Quick entry validation:** resolved. Require kcal greater than zero and macros
   non-negative; warn when macros exceed calories but allow saving.
7. **Duplicate detection:** resolved. Flag the same food, quantity, meal, and a close
   timestamp; never block the member.
