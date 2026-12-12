# NUT — Nutrition

## 4. Functional requirements


### NUT-R01 · Manual foods
- **Statement:** The member MUST be able to create, edit, search and delete their own manual foods, defined per 100 g or 100 ml with kcal, protein, carbohydrates and fat required and optional fiber and serving size, and no member MUST reach another member's foods.
- **Evidence** (internal): fitos-backend@66d19ed14335818b89e00d280496c16f68a99a49 app/nutrition/foods.py:80 · create_food



#### NUT-001 · A manual food is created with its macros
- **Type:** Success
- **Priority:** High
- **Given** a signed-in member
- **When** the member creates Avena per 100 g with 370 kcal, 13 g protein, 60 g carbohydrates and 7 g fat
- **Then** the response is 201 with the food marked manual and it appears in the member's foods
- **Verification:** Backend: Automated


#### NUT-002 · A food without its required macros is rejected
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves a food with no name, a missing macro or a negative value
- **Then** the response is 422 with the offending fields, no food is created and the form shows the error
- **Verification:** Backend: Automated · Web: Automated


#### NUT-003 · Fiber is optional on a food
- **Type:** Success
- **Given** a signed-in member
- **When** the member saves one food with 8 g of fiber per 100 g and another without fiber
- **Then** both are saved, the second has no fiber value and not zero, and a logged entry carries fiber only when its food has it
- **Verification:** Backend: Automated


#### NUT-004 · Foods are searched by name ignoring letter case
- **Type:** Success
- **Given** three foods named Avena, Arroz and Pollo
- **When** the member searches for av
- **Then** only Avena is returned and an empty search lists all foods ordered by name
- **Verification:** Backend: Automated


#### NUT-005 · A member's foods are private
- **Type:** Failure
- **Given** a food of another member
- **When** a member reads, edits or deletes it
- **Then** each request answers 404 and the food is unchanged
- **Verification:** Backend: Automated

### NUT-R02 · Meal labels
- **Statement:** Each member MUST have an ordered set of meal labels, four by default and at most eight, that can be renamed, reordered, added and removed for all days, and a label with entries MUST NOT be removable.
- **Evidence** (internal): fitos-backend@66d19ed14335818b89e00d280496c16f68a99a49 app/nutrition/meals.py:48 · create_meal



#### NUT-006 · Four meal labels exist by default
- **Type:** Success
- **Given** a member who never opened Nutrición
- **When** the member reads the meal labels
- **Then** Desayuno, Comida, Cena and Snacks are returned in that order
- **Verification:** Backend: Automated · Web: Automated

#### NUT-007 · A ninth meal label is rejected
- **Type:** Failure
- **Given** a member with eight meal labels
- **When** the member adds another label
- **Then** the response is 422 max_labels and the labels are unchanged
- **Verification:** Backend: Automated


#### NUT-008 · Labels are renamed and reordered for all days
- **Type:** Success
- **Given** a member with entries under Snacks
- **When** the member renames Snacks to Merienda and moves it before Cena
- **Then** the new name and order apply to every date and the existing entries appear under Merienda
- **Verification:** Backend: Automated · Web: Automated

#### NUT-009 · A label with entries cannot be removed
- **Type:** Failure
- **Given** a label with one entry and an empty label
- **When** the member removes each of them
- **Then** the label with entries answers 409 label_has_entries and stays, the empty label answers 204 and the web explains the block
- **Verification:** Backend: Automated · Web: Automated

### NUT-R03 · Entries are snapshots
- **Statement:** Logging a food MUST store an entry with the food's name and values at that moment, computed in code from the quantity, so that editing or deleting the food never rewrites logged entries, and entries MUST NOT be created for future dates in the member's timezone.
- **Evidence** (internal): fitos-backend@66d19ed14335818b89e00d280496c16f68a99a49 app/nutrition/entries.py:59 · create_entry



#### NUT-010 · A logged food stores values computed from the quantity
- **Type:** Success
- **Priority:** High
- **Given** Avena with 370 kcal per 100 g
- **When** the member logs 50 g in Desayuno for today
- **Then** the response is 201 with 185 kcal and the macros computed in code, and the web previews the same values before saving
- **Verification:** Backend: Automated


#### NUT-011 · A serving is converted with the food's serving size
- **Type:** Success
- **Given** a food with a serving size of 30 g
- **When** the member logs 2 servings
- **Then** the entry is computed from 60 g and a food without a serving size rejects the unit serving with 422
- **Verification:** Backend: Automated


#### NUT-012 · Entries keep the snapshot when the food changes
- **Type:** Success
- **Priority:** High
- **Given** an entry logged from Avena
- **When** the member edits the kcal of Avena
- **Then** the existing entry keeps its logged values and the next entry uses the new ones
- **Verification:** Backend: Automated


#### NUT-013 · Entries survive the deletion of their food
- **Type:** Success
- **Given** an entry logged from Avena
- **When** the member deletes Avena
- **Then** the response is 204 and the entry keeps its name and values in the day
- **Verification:** Backend: Automated


#### NUT-014 · An entry needs a valid quantity and meal
- **Type:** Failure
- **Given** a signed-in member
- **When** the member logs a quantity of zero, an unknown unit or a meal label of another member
- **Then** the response is 422 or 404 and nothing is logged
- **Verification:** Backend: Automated


#### NUT-015 · A future date is read-only
- **Type:** Failure
- **Given** a member in Europe/Madrid at 23:30 UTC on 31 December
- **When** the member logs an entry for 2 January and another for 1 January
- **Then** 2 January is rejected with 422 future_date, 1 January is accepted because it is today in the member's timezone, and the web shows a future day without add actions
- **Verification:** Backend: Automated · Web: Automated

#### NUT-016 · Editing an entry recalculates from its snapshot
- **Type:** Success
- **Given** an entry of 50 g of Avena whose food was edited afterwards
- **When** the member changes the quantity to 100 g and moves it to Cena
- **Then** the values are recomputed from the snapshot, not from the edited food, and the entry appears under Cena
- **Verification:** Backend: Automated · Web: Automated

#### NUT-017 · Deleting an entry updates the day
- **Type:** Success
- **Given** a day with two entries
- **When** the member deletes one and another member requests the same entry
- **Then** the totals drop by its values, the owner gets 204 and the other member gets 404
- **Verification:** Backend: Automated · Web: Automated

### NUT-R04 · Quick entry
- **Statement:** The member MUST be able to log kcal and macros typed directly, always marked as a quick entry without a food, with optional fiber, kcal above zero and macros not negative, and an incoherent combination, with kcal differing more than 20 % of the typed kcal from 4 kcal per gram of protein and carbohydrates and 9 per gram of fat, MUST warn without blocking.
- **Evidence** (internal): fitos-backend@66d19ed14335818b89e00d280496c16f68a99a49 app/nutrition/entries.py:77 · create_quick

#### NUT-018 · A quick entry is saved and badged
- **Type:** Success
- **Given** a member without a suitable food
- **When** the member saves 400 kcal, 20 g protein, 40 g carbohydrates and 15 g fat without a label
- **Then** the entry is saved as a quick entry with no food, counts in the day and shows the badge Entrada rápida
- **Verification:** Backend: Automated · Web: Automated


#### NUT-019 · A quick entry needs positive kcal and non-negative macros
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves a quick entry with zero kcal or a negative macro
- **Then** the response is 422 and nothing is logged
- **Verification:** Backend: Automated


#### NUT-020 · An incoherent quick entry warns but saves
- **Type:** Success
- **Given** a quick entry whose macros imply far fewer kcal than typed
- **When** the member saves 900 kcal with 10 g protein, 10 g carbohydrates and 5 g fat
- **Then** the entry is saved with a coherence warning when kcal differ more than 20 % of the typed kcal from 4/4/9 and the web shows the warning
- **Verification:** Backend: Automated · Web: Automated

### NUT-R05 · Day view
- **Statement:** Día MUST list the entries of the selected date grouped by meal label and show the day totals of kcal, protein, carbohydrates and fat computed in code from the entries, plus fiber only from entries that have it and marked partial, showing no totals instead of zeros on an empty day and rounding only for display.
- **Evidence** (internal): fitos-backend@66d19ed14335818b89e00d280496c16f68a99a49 app/nutrition/day.py:20 · get_day



#### NUT-021 · The day lists entries by meal with computed totals
- **Type:** Success
- **Priority:** High
- **Given** entries in Desayuno and Comida for today
- **When** the member opens Día
- **Then** entries are grouped by meal in label order and the totals of kcal, protein, carbohydrates and fat are the sums of their unrounded values
- **Verification:** Backend: Automated


#### NUT-022 · Display rounding is applied only when showing values
- **Type:** Success
- **Given** three entries of 33 g of Avena
- **When** the member reads the day
- **Then** the API sums unrounded values and the web shows kcal as a whole number and macros with one decimal and a Spanish comma
- **Verification:** Backend: Automated · Web: Automated


#### NUT-023 · Fiber is totaled only from entries that have it
- **Type:** Success
- **Given** a day with an entry of 3 g of fiber, another without fiber and a quick entry with 2 g
- **When** the member reads the day
- **Then** the fiber total is 5 g and flagged partial, a day with no fiber data has no fiber total and never shows zero, and the web shows the partial mark
- **Verification:** Backend: Automated · Web: Automated


#### NUT-024 · An empty day shows no totals
- **Type:** Success
- **Given** a day without entries
- **When** the member opens Día
- **Then** the totals are absent and not zero, the text Aún no hay comidas is shown and Añadir alimento is the primary action
- **Verification:** Backend: Automated · Web: Automated


#### NUT-025 · The day defaults to today in the member's timezone
- **Type:** Success
- **Given** a member in Europe/Madrid at 23:30 UTC on 31 December
- **When** the member requests the day without a date
- **Then** the day returned is 1 January
- **Verification:** Backend: Automated


#### NUT-026 · The selected date is addressable by URL
- **Type:** Success
- **Given** a member on Nutrición
- **When** the member opens ?fecha=2026-12-01 and reloads
- **Then** the day of 1 December is shown both times
- **Verification:** Web: Automated


#### NUT-027 · Nutrition requires a session
- **Type:** Failure
- **Given** a visitor without a session
- **When** the visitor calls any nutrition route
- **Then** each answers 401
- **Verification:** Backend: Automated

### NUT-R06 · Nutrición tab
- **Statement:** The authenticated shell MUST show Nutrición as a fourth tab after Hoy, Entreno and Progreso in the sidebar, the icon rail and the bottom bar, opening Día.
- **Evidence** (internal): fitos-web@98084e54d0924ddb6351e152d930c0d6ee92ff83 app/shell/destinations.ts:7 · destinations



#### NUT-028 · Nutrición is the fourth shell tab
- **Type:** Success
- **Given** a signed-in member
- **When** the member opens the app at 1280, 768 and 390 px
- **Then** the sidebar, the icon rail and the bottom bar show Hoy, Entreno, Progreso and Nutrición and Nutrición opens Día
- **Verification:** Web: Manual

### NUT-R07 · Design gates for nutrition
- **Statement:** Each new nutrition screen MUST have an accepted concept at 390 and 1280 px in light and dark that reuses the shell patterns, shows empty, loading, error and saved states and records any deviation from DESIGN.md.
- **Evidence** (internal): fitos-web@98084e54d0924ddb6351e152d930c0d6ee92ff83 docs/design/concepts/10a/manifest.json:1


#### NUT-029 · Each new nutrition screen has an accepted concept
- **Type:** Success
- **Given** the Día and add food screens, each with its concept file
- **When** the concepts are reviewed against the design gates
- **Then** each concept meets the gates, reuses the shell patterns and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual

### NUT-R08 · Prefilled nutrient values use the app format
- **Statement:** A food form prefilled from another source, such as an Open Food Facts copy, MUST show every nutrient value rounded to at most one decimal and with the decimal comma, never the raw float of the source.
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/OffCopyForm.tsx:6 · OffCopyForm
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/shared/decimal.ts:22 · formatDecimal


#### NUT-030 · The Open Food Facts copy shows rounded values
- **Type:** Success
- **Given** an Open Food Facts product with protein 6.300000190734863 g per 100 g
- **When** the member opens the copy form
- **Then** the protein field shows «6,3» and the other macros show at most one decimal, and saving without edits stores 6.3
- **Verification:** Web: Automated

## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.2.0 | v0.2.0 | Delivery | NUT-001, NUT-002, NUT-003, NUT-004, NUT-005, NUT-006, NUT-007, NUT-008, NUT-009, NUT-010, NUT-011, NUT-012, NUT-013, NUT-014, NUT-015, NUT-016, NUT-017, NUT-018, NUT-019, NUT-020, NUT-021, NUT-022, NUT-023, NUT-024, NUT-025, NUT-026, NUT-027, NUT-028, NUT-029, NUT-R01, NUT-R02, NUT-R03, NUT-R04, NUT-R05, NUT-R06, NUT-R07 |
| v0.9.1 | v0.9.1 | Delivery | NUT-030, NUT-R08 |
| v0.9.2 | v0.9.2 | Delivery | NUT-006, NUT-008, NUT-015, NUT-016, NUT-017, NUT-020, NUT-029, NUT-R04 |
