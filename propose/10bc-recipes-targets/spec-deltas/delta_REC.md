# REC — Recipes

## REC

### REC-R01 · Recipes
- **Delta:** new
- **Statement:** The member MUST be able to create, read, edit, duplicate and delete their own recipes, each with a name unique among theirs, 1 to 100 servings (decimals allowed) and 1 to 30 ingredients taken from their own manual foods with a positive quantity in the food's basis unit or in servings, and no member MUST reach another member's recipes.

#### REC-001 · A recipe is created from the member's foods
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** Avena per 100 g with 370 kcal, 13 g protein, 60 g carbohydrates and 7 g fat and Leche per 100 ml with 46 kcal, 3.4 g protein, 4.8 g carbohydrates and 1 g fat
- **When** the member creates Gachas with 2 servings from 80 g of Avena and 300 ml of Leche
- **Then** the response is 201 with the batch at 434 kcal, 20.6 g protein, 62.4 g carbohydrates and 8.6 g fat and one serving at 217 kcal, 10.3 g protein, 31.2 g carbohydrates and 4.3 g fat
- **Verification:** Backend: Automated


#### REC-002 · An invalid recipe is rejected
- **Delta:** new
- **Type:** Failure
- **Given** a signed-in member with Avena and Leche
- **When** the member saves a recipe with no name, a name already used ignoring case, 0 or 101 servings, no ingredients, 31 ingredients, a quantity of zero, ml for a food measured in g, servings for a food without a serving size or the same food twice
- **Then** the response is 422 with the code and the offending fields, no recipe is created and the form shows the error
- **Verification:** Backend: Automated · Web: Automated


#### REC-003 · A recipe cannot use another member's food
- **Delta:** new
- **Type:** Failure
- **Given** a food owned by another member
- **When** the member saves a recipe with that food
- **Then** the response is 404 and no recipe is created
- **Verification:** Backend: Automated


#### REC-004 · Recipes are listed by name with their per-serving values
- **Delta:** new
- **Type:** Success
- **Given** a member with the recipes Gachas and Arroz
- **When** the member reads the recipe list
- **Then** both are returned ordered by name with servings, ingredient count and per-serving values
- **Verification:** Backend: Automated


#### REC-005 · Editing a recipe recomputes its values
- **Delta:** new
- **Type:** Success
- **Given** the recipe Gachas with 2 servings
- **When** the member changes it to 4 servings and 100 g of Avena
- **Then** the response is 200 with the new ingredients and values and the name stays valid for the same recipe
- **Verification:** Backend: Automated


#### REC-006 · A recipe is duplicated with a copy name
- **Delta:** new
- **Type:** Success
- **Given** the recipe Gachas
- **When** the member duplicates it twice
- **Then** the copies are named Gachas (copia) and Gachas (copia 2) with the same ingredients and servings
- **Verification:** Backend: Automated


#### REC-007 · Deleting a recipe keeps the logged entries
- **Delta:** new
- **Type:** Success
- **Given** a recipe logged in Desayuno today
- **When** the member deletes the recipe
- **Then** the response is 204 and the entry keeps its name and values
- **Verification:** Backend: Automated


#### REC-008 · A member's recipes are private
- **Delta:** new
- **Type:** Failure
- **Given** a recipe owned by another member
- **When** a member reads, edits, duplicates or deletes it, or a visitor without a session calls any recipe route
- **Then** the member's requests answer 404 and the visitor's answer 401, and the recipe is unchanged
- **Verification:** Backend: Automated


### REC-R02 · Recipe values
- **Delta:** new
- **Statement:** Recipe values MUST be computed in code from the current foods of their ingredients and from unrounded values, with fiber only from the ingredients that have it and marked partial; editing a food MUST update the recipes that use it, and deleting a food used by a recipe MUST be rejected naming those recipes.

#### REC-009 · Per-serving values divide the batch from unrounded values
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a recipe of 100 g of Avena in 3 servings
- **When** the member reads the recipe
- **Then** the API returns 123.3333 kcal per serving, 4.3333 g protein, 20 g carbohydrates and 2.3333 g fat and the web shows 123 kcal and the macros with one decimal and a Spanish comma
- **Verification:** Backend: Automated · Web: Automated


#### REC-010 · Recipe fiber is partial when an ingredient lacks it
- **Delta:** new
- **Type:** Success
- **Given** a recipe with an ingredient of 3 g of fiber and another without fiber
- **When** the member reads the recipe, and then another with no fiber at all
- **Then** the first has the fiber total flagged partial, the second has no fiber and not zero
- **Verification:** Backend: Automated


#### REC-011 · Editing a food updates the recipes that use it
- **Delta:** new
- **Type:** Success
- **Given** the recipe Gachas with 80 g of Avena
- **When** the member changes the kcal of Avena
- **Then** reading the recipe returns the new values
- **Verification:** Backend: Automated


#### REC-012 · A food used by a recipe cannot be deleted
- **Delta:** new
- **Type:** Failure
- **Priority:** High
- **Given** the food Avena used by the recipes Gachas and Tortitas
- **When** the member deletes Avena
- **Then** the response is 409 food_in_recipe listing Gachas and Tortitas, the food is kept and the web names the recipes
- **Verification:** Backend: Automated · Web: Automated


### REC-R03 · Logging a recipe
- **Delta:** new
- **Statement:** The member MUST be able to log a recipe into a meal of a date by servings, decimals allowed, as an entry whose values are the recipe's per-serving values at that moment times the servings, which later edits or deletion of the recipe or edits to its ingredient foods MUST never rewrite.

#### REC-013 · A recipe is logged by servings as a snapshot
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** the recipe Gachas at 217 kcal per serving
- **When** the member logs 0.5 servings in Desayuno today
- **Then** the response is 201 with an entry of 108.5 kcal, source manual, the recipe reference and unit serving, and the day lists it under Desayuno with the recipe name
- **Verification:** Backend: Automated


#### REC-014 · Recipe entries keep the snapshot when the recipe changes
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** an entry of 1 serving of Gachas
- **When** the member edits an ingredient food, then edits the recipe and later deletes it
- **Then** the entry keeps its name, quantity and values after each change
- **Verification:** Backend: Automated


#### REC-015 · A recipe entry needs valid servings, date and owners
- **Delta:** new
- **Type:** Failure
- **Given** a signed-in member
- **When** the member logs 0 or negative servings, a date after today, or a recipe or label of another member
- **Then** the responses are 422 invalid_quantity, 422 future_date and 404 and no entry is created
- **Verification:** Backend: Automated


#### REC-016 · Editing a recipe entry recomputes from its snapshot
- **Delta:** new
- **Type:** Success
- **Given** an entry of 1 serving of Gachas at 217 kcal
- **When** the member changes the quantity to 2 servings and then edits the recipe
- **Then** the entry shows 434 kcal and the recipe edit does not change it
- **Verification:** Backend: Automated


### REC-R04 · Recetas segment
- **Delta:** new
- **Statement:** Nutrición MUST offer Recetas as a segment with the recipe list, detail and editor, each addressable by URL, an editor that previews the batch and per-serving values before saving, and a Registrar action that logs a recipe by servings into a meal.

#### REC-017 · Recetas lists the member's recipes with an empty state
- **Delta:** new
- **Type:** Success
- **Given** a member with recipes, and another without any
- **When** the member opens Recetas
- **Then** the first sees name, servings and per-serving kcal for each recipe and the second sees Aún no hay recetas with Crear receta as the primary action
- **Verification:** Web: Automated


#### REC-018 · The editor previews the recipe before saving
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a member in the recipe editor
- **When** the member adds ingredients from their foods with quantities and servings
- **Then** the batch and per-serving values update as they change, saving stays disabled until the recipe is valid and a food without required macros cannot be added
- **Verification:** Web: Automated


#### REC-019 · A recipe is logged from its detail
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a recipe detail open
- **When** the member taps Registrar, chooses 1.5 servings and Comida and confirms
- **Then** the sheet previews the values, the entry is created and appears in Día under Comida
- **Verification:** Web: Automated


#### REC-020 · Recipe screens are addressable by URL
- **Delta:** new
- **Type:** Success
- **Given** a member on a recipe screen
- **When** the member opens /app/nutricion/recetas, /app/nutricion/recetas/nueva, a recipe detail and its /editar and reloads each
- **Then** the same screen is shown every time
- **Verification:** Web: Automated


#### REC-021 · Recetas and its editor work at three widths
- **Delta:** new
- **Type:** Success
- **Given** a member with recipes
- **When** the member opens Recetas, its detail and the editor at 1280, 768 and 390 px in light and dark
- **Then** the layout follows the shell patterns, rows are stacked on mobile, the editor uses its step flow and nothing is clipped
- **Verification:** Web: Manual


### REC-R05 · Design gate for recipes
- **Delta:** new
- **Statement:** Recetas and the recipe editor MUST have an accepted concept at 390 and 1280 px in light and dark that reuses the shell patterns, shows empty, loading, error and saved states, drafts Spanish copy at final length and records any deviation from DESIGN.md.

#### REC-022 · The recipe screens have an accepted concept
- **Delta:** new
- **Type:** Success
- **Given** the Recetas list and the recipe editor built by this propose
- **When** the concept is reviewed against the design gates
- **Then** it meets the gates, reuses the shell patterns and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual
