# NUT — Nutrition

## NUT

### NUT-R04 · Quick entry
- **Delta:** modified
- **Reason:** Base of the 20 % stated.
- **Statement:** The member MUST be able to log kcal and macros typed directly, always marked as a quick entry without a food, with optional fiber, kcal above zero and macros not negative, and an incoherent combination, with kcal differing more than 20 % of the typed kcal from 4 kcal per gram of protein and carbohydrates and 9 per gram of fat, MUST warn without blocking.

#### NUT-006 · Four meal labels exist by default
- **Delta:** modified
- **Requirement:** NUT-R02
- **Reason:** The web part is verified by the existing test with the title of the case instead of by hand.
- **Type:** Success
- **Given** a member who never opened Nutrición
- **When** the member reads the meal labels
- **Then** Desayuno, Comida, Cena and Snacks are returned in that order
- **Verification:** Backend: Automated · Web: Automated

#### NUT-008 · Labels are renamed and reordered for all days
- **Delta:** modified
- **Requirement:** NUT-R02
- **Reason:** The web part is verified by the existing test with the title of the case instead of by hand.
- **Type:** Success
- **Given** a member with entries under Snacks
- **When** the member renames Snacks to Merienda and moves it before Cena
- **Then** the new name and order apply to every date and the existing entries appear under Merienda
- **Verification:** Backend: Automated · Web: Automated

#### NUT-015 · A future date is read-only
- **Delta:** modified
- **Requirement:** NUT-R03
- **Reason:** The web part is verified by the existing test with the title of the case instead of by hand.
- **Type:** Failure
- **Given** a member in Europe/Madrid at 23:30 UTC on 31 December
- **When** the member logs an entry for 2 January and another for 1 January
- **Then** 2 January is rejected with 422 future_date, 1 January is accepted because it is today in the member's timezone, and the web shows a future day without add actions
- **Verification:** Backend: Automated · Web: Automated

#### NUT-016 · Editing an entry recalculates from its snapshot
- **Delta:** modified
- **Requirement:** NUT-R03
- **Reason:** The web part is verified by the existing test with the title of the case instead of by hand.
- **Type:** Success
- **Given** an entry of 50 g of Avena whose food was edited afterwards
- **When** the member changes the quantity to 100 g and moves it to Cena
- **Then** the values are recomputed from the snapshot, not from the edited food, and the entry appears under Cena
- **Verification:** Backend: Automated · Web: Automated

#### NUT-017 · Deleting an entry updates the day
- **Delta:** modified
- **Requirement:** NUT-R03
- **Reason:** The web part is verified by the existing test with the title of the case instead of by hand.
- **Type:** Success
- **Given** a day with two entries
- **When** the member deletes one and another member requests the same entry
- **Then** the totals drop by its values, the owner gets 204 and the other member gets 404
- **Verification:** Backend: Automated · Web: Automated

#### NUT-020 · An incoherent quick entry warns but saves
- **Delta:** modified
- **Requirement:** NUT-R04
- **Reason:** The web part is verified by the existing test with the title of the case instead of by hand.
- **Type:** Success
- **Given** a quick entry whose macros imply far fewer kcal than typed
- **When** the member saves 900 kcal with 10 g protein, 10 g carbohydrates and 5 g fat
- **Then** the entry is saved with a coherence warning when kcal differ more than 20 % of the typed kcal from 4/4/9 and the web shows the warning
- **Verification:** Backend: Automated · Web: Automated

#### NUT-029 · Each new nutrition screen has an accepted concept
- **Delta:** modified
- **Requirement:** NUT-R07
- **Reason:** Neutral wording.
- **Type:** Success
- **Given** the Día and add food screens, each with its concept file
- **When** the concepts are reviewed against the design gates
- **Then** each concept meets the gates, reuses the shell patterns and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual
