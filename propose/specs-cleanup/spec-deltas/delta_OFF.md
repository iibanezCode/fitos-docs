# OFF — Open Food Facts

## OFF

### OFF-R01 · Open Food Facts access
- **Delta:** modified
- **Reason:** Rewritten to what the code and the contract do: what is retried, what is not, the Retry-After default and cap, and the unreadable answer.
- **Statement:** The backend MUST query the public Open Food Facts API with an explicit user agent and a base URL read from FITOS_OFF_BASE_URL, sending only the query text or the barcode digits; an attempt MUST time out after 5 seconds, and a timeout, a connection failure or a 5xx answer MUST be retried once while a 429 and an unreadable answer MUST NOT be retried; a 429 MUST be honored by its Retry-After, 30 seconds when it is absent or invalid and at most 300, and repeated failures MUST back off at 5, 10, 20, 40 and 60 seconds; every failure, an unreadable answer included, MUST answer 503 off_unavailable with its reason and the seconds to wait, and a result that could not be fetched MUST never be returned as empty or as not found; found products MUST be cached for 24 hours, never served stale and never cached when not found, and searches MUST never be cached; no test MUST reach the real service.

### OFF-R05 · Data quality labels
- **Delta:** modified
- **Reason:** The conversion phrase is cut (no kJ conversion is verified) and the base of the 20 % is stated.
- **Statement:** A product MUST be labeled «Datos incompletos» and listed with the missing values when kcal, protein, carbohydrates or fat is absent, and MUST be flagged when its kcal differ more than 20 % of the typed or declared kcal from 4·protein + 4·carbohydrates + 9·fat; an incomplete product MUST NOT be logged or saved until the member supplies every missing macro, and no value MUST ever be invented.

#### OFF-039 · Ajustes shows the attribution
- **Delta:** modified
- **Requirement:** OFF-R09
- **Reason:** Duplicate contract point removed: it repeated the steps and the tests of OFF-010 (one case, one linked test).
- **Type:** Success
- **Given** a signed-in member
- **When** the member opens Ajustes > Datos y privacidad
- **Then** the text «Datos de Open Food Facts (ODbL)» and its link to the source and the licence are shown
- **Verification:** Web: Automated

#### OFF-051 · The search screens have an accepted concept
- **Delta:** modified
- **Requirement:** OFF-R13
- **Reason:** Neutral wording.
- **Type:** Success
- **Given** the Open Food Facts search screens, each with its concept file
- **When** the person reviews the search, detail, copy form and Ajustes attribution concept against the design gates
- **Then** it meets the gates, reuses the shell patterns, shows empty, loading, error, unavailable and saved states and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual

#### OFF-052 · The scan screens have an accepted concept
- **Delta:** modified
- **Requirement:** OFF-R13
- **Reason:** Neutral wording.
- **Type:** Success
- **Given** the barcode scan screens, each with its concept file
- **When** the person reviews the barcode scan concept against the design gates
- **Then** it shows the permission, scanning, unreadable, unsupported and denied states with the typed field, meets the gates and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual
