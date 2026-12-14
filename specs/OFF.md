# OFF — Open Food Facts

## 4. Functional requirements


### OFF-R01 · Open Food Facts access
- **Statement:** The backend MUST query the public Open Food Facts API with an explicit user agent and a base URL read from FITOS_OFF_BASE_URL, sending only the query text or the barcode digits; an attempt MUST time out after 5 seconds, and a timeout, a connection failure or a 5xx answer MUST be retried once while a 429 and an unreadable answer MUST NOT be retried; a 429 MUST be honored by its Retry-After, 30 seconds when it is absent or invalid and at most 300, and repeated failures MUST back off at 5, 10, 20, 40 and 60 seconds; every failure, an unreadable answer included, MUST answer 503 off_unavailable with its reason and the seconds to wait, and a result that could not be fetched MUST never be returned as empty or as not found; found products MUST be cached for 24 hours, never served stale and never cached when not found, and searches MUST never be cached; no test MUST reach the real service.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/off/client.py:128 · fetch_json
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/off/client.py:70 · _retry_after
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/off/cache.py:13 · get_fresh
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/off/config.py:8 · off_settings

#### OFF-001 · Every request to the service carries the explicit user agent
- **Type:** Success
- **Priority:** High
- **Given** OFF is simulated and the user agent is «FitOS/0.1 (test)»
- **When** a signed-in member looks up the code 8410000001013
- **Then** the simulated service receives one GET to /api/v2/product/8410000001013.json with that User-Agent and no cookie, authorization or member identifier
- **Verification:** Backend: Automated


#### OFF-002 · The service URL comes from FITOS_OFF_BASE_URL
- **Type:** Success
- **Given** FITOS_OFF_BASE_URL set to http://off.test and then not set
- **When** the settings are read twice
- **Then** the base URL is http://off.test the first time and https://world.openfoodfacts.org the second, and every test request goes to a simulated transport
- **Verification:** Backend: Automated


#### OFF-003 · A timeout is retried once and then reported as unavailable
- **Type:** Failure
- **Priority:** High
- **Given** a simulated service that does not answer within 5 seconds
- **When** the member looks up 8410000001013
- **Then** two attempts are made 1 second apart, the response is 503 off_unavailable with reason timeout and retry_after_s 5 and it is never a 200 with an empty result
- **Verification:** Backend: Automated


#### OFF-004 · A 429 is honored for its Retry-After seconds
- **Type:** Failure
- **Priority:** High
- **Given** a simulated service that answers 429 with Retry-After 20
- **When** the member looks up a code, again 10 seconds later and again 21 seconds later
- **Then** the first answer is 503 rate_limited with retry_after_s 20 after one request, the second is 503 with retry_after_s 10 and sends no request, and the third calls the service
- **Verification:** Backend: Automated


#### OFF-005 · Repeated failures back off at 5, 10 and 20 seconds
- **Type:** Failure
- **Given** a simulated service that answers 500
- **When** the member looks up a code, waits 5 seconds and looks up again, waits 10 seconds and looks up again, and then the service recovers and one lookup succeeds
- **Then** each call makes two attempts and answers 503 error with retry_after_s 5, 10 and 20, no request leaves during a wait, and after the success the next failure waits 5 seconds again
- **Verification:** Backend: Automated


#### OFF-006 · A found product is cached for 24 hours
- **Type:** Success
- **Priority:** High
- **Given** a product fetched at 10:00
- **When** the member looks up it again 23 hours and 59 minutes later and once more 24 hours and 1 minute after the fetch
- **Then** the first answer has cached true with no new request and the second calls the service again and refreshes the cache
- **Verification:** Backend: Automated


#### OFF-007 · An old cached product is not served when the service fails
- **Type:** Failure
- **Given** a product cached 25 hours ago and a service that is down
- **When** the member looks up it
- **Then** the response is 503 off_unavailable and the old product is not returned
- **Verification:** Backend: Automated


#### OFF-008 · Searches are never cached
- **Type:** Success
- **Given** a search for «avena» answered by the simulated service
- **When** the member repeats the same search twice and then looks up one of the codes found
- **Then** each search sends its own request, and the lookup calls the service because searches never fill the product cache
- **Verification:** Backend: Automated

### OFF-R02 · Nutrition search needs a session
- **Statement:** Every Open Food Facts route MUST answer 401 without a session.
- **Evidence** (internal): fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/off/router.py:42 · product_by_code



#### OFF-009 · The Open Food Facts routes require a session
- **Type:** Failure
- **Given** a visitor without a session
- **When** the visitor calls the product, search and save routes
- **Then** each answers 401
- **Verification:** Backend: Automated

### OFF-R03 · Product by barcode
- **Statement:** The member MUST be able to look up a product by a barcode of 8, 12, 13 or 14 digits and receive its name, brand, basis, values per 100 g or 100 ml, optional fiber and serving size, whether it is complete, its source link and attribution, and the id of the member's own copy when there is one; a code that is not found, or whose product has no name, MUST answer 404 and the web MUST then offer to create a manual food; the basis MUST be ml only when the quantity text ends in a number followed by ml, cl or l; a malformed code MUST be rejected without calling the service.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/off/router.py:42 · product_by_code
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/off/product.py:36 · to_product
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/off.ts:38 · validCode



#### OFF-010 · A product is found by its barcode
- **Type:** Success
- **Priority:** High
- **Given** the service has Avena integral, brand Marca Ejemplo, quantity «500 g», 372 kcal, 13.5 g protein, 58.7 g carbohydrates, 7 g fat, 10 g fiber and a serving of 40 g per 100 g
- **When** the member looks up 8410000001013
- **Then** the response is 200 with basis g, those values, serving_size 40, complete true, missing empty, coherence_warning false, the source link, the attribution, saved_food_id null and cached false
- **Verification:** Backend: Automated


#### OFF-011 · Only a number followed by ml, cl or l makes a product per 100 ml
- **Type:** Success
- **Given** products with quantity «1 l», «330 ml», «33 cl» and «1,5L» and 46 kcal each, others with quantity «500 g», «Pack de papel», «l» and no quantity, and one with a serving_quantity of 0
- **When** the member looks up each
- **Then** the first four have basis ml, the others have basis g and the one with a serving_quantity of 0 has serving_size null
- **Verification:** Backend: Automated


#### OFF-012 · An unknown code is not found and not cached
- **Type:** Failure
- **Priority:** High
- **Given** the service answers status 0 for 8412345678905
- **When** the member looks up that code twice
- **Then** the response is 404 product_not_found both times with two requests to the service, and the web offers Crear alimento manual
- **Verification:** Backend: Automated · Web: Automated


#### OFF-013 · A malformed barcode is rejected without calling the service
- **Type:** Failure
- **Given** a signed-in member
- **When** the member looks up 12345, 84100000010a, a code of 15 digits and a blank code, and then 84100009, 841000000108, 8410000001013 and 84100000010107
- **Then** the first four answer 422 invalid_barcode and call nothing, the next four are accepted as valid lengths, and the web shows «Escribe 8, 12, 13 o 14 dígitos» without calling
- **Verification:** Backend: Automated · Web: Automated


#### OFF-014 · A looked up product shows the member's copy
- **Type:** Success
- **Given** a member who saved 8410000001013
- **When** the member looks up it again
- **Then** saved_food_id is the id of the copy and the detail offers Ver mi copia instead of saving again
- **Verification:** Backend: Automated · Web: Automated


#### OFF-053 · A product with no name is not found
- **Type:** Failure
- **Priority:** High
- **Given** the service has a product for 8410000001099 with nutrients and no product_name, and another whose product_name is blank spaces
- **When** the member looks up each code twice and then saves the first one with a name in the overrides
- **Then** the lookup answers 404 product_not_found each time with two requests to the service and nothing cached, the save answers 404 product_not_found and creates no food, and the search leaves both out
- **Verification:** Backend: Automated

### OFF-R04 · Search by name or brand
- **Statement:** The member MUST be able to search Open Food Facts by name or brand with an explicit submit and a query of 2 to 100 characters, receive pages of 20 products in the order of the service with the total, and tell an empty result apart from an unavailable service; products with no name or code MUST be left out.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/off/search.py:43 · search
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/OffSearch.tsx:9 · OffSearch



#### OFF-015 · A search returns products in the service order
- **Type:** Success
- **Priority:** High
- **Given** the service has 3 products for «avena»: Avena integral, Bebida de avena and Galletas de avena which lacks carbohydrates and fat
- **When** the member searches avena
- **Then** the response is 200 with query avena, page 1, page_size 20, total 3, has_more false and the three products in the service's order, the last with complete false
- **Verification:** Backend: Automated


#### OFF-016 · A search matches the brand
- **Type:** Success
- **Given** products of the brand Marca Ejemplo
- **When** the member searches «Marca Ejemplo»
- **Then** the service receives search_terms «Marca Ejemplo» with page_size 20 and each item shows that brand
- **Verification:** Backend: Automated


#### OFF-017 · A search is paged by 20
- **Type:** Success
- **Given** a service that reports 45 products for a query
- **When** the member asks page 1, page 3 and then page 0 and page x
- **Then** page 1 has 20 items and has_more true, page 3 has 5 items and has_more false, and the last two answer 422 invalid_page with no request
- **Verification:** Backend: Automated


#### OFF-018 · A query shorter than 2 or longer than 100 characters is rejected
- **Type:** Failure
- **Given** a signed-in member
- **When** the member searches a blank text, «a» and a text of 101 characters
- **Then** each answers 422 invalid_query with no request to the service, and the web does not submit them
- **Verification:** Backend: Automated · Web: Automated


#### OFF-019 · A search with no products is empty and not unavailable
- **Type:** Success
- **Given** a service that finds nothing for «zzzxq»
- **When** the member searches it
- **Then** the response is 200 with items empty and total 0 and the web shows «Sin resultados» with a hint about spelling, the barcode and creating a manual food
- **Verification:** Backend: Automated · Web: Automated


#### OFF-020 · Products with no name or code are left out
- **Type:** Success
- **Given** a service answer with four products, one with no name and one with no code, and a count of 4
- **When** the member searches
- **Then** two items are returned and total stays 4
- **Verification:** Backend: Automated


#### OFF-021 · An unavailable service is never an empty search
- **Type:** Failure
- **Priority:** High
- **Given** a service that times out
- **When** the member searches avena
- **Then** the response is 503 off_unavailable and not an empty 200, and the web says «Open Food Facts no está disponible ahora. Tus alimentos siguen funcionando.», disables Reintentar for the seconds to wait and keeps Mis alimentos usable
- **Verification:** Backend: Automated · Web: Automated

### OFF-R05 · Data quality labels
- **Statement:** A product MUST be labeled «Datos incompletos» and listed with the missing values when kcal, protein, carbohydrates or fat is absent, and MUST be flagged when its kcal differ more than 20 % of the typed or declared kcal from 4·protein + 4·carbohydrates + 9·fat; an incomplete product MUST NOT be logged or saved until the member supplies every missing macro, and no value MUST ever be invented.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/off/product.py:36 · to_product
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/OffProductDetail.tsx:5 · OffProductDetail

#### OFF-022 · An incomplete product is labeled and keeps its gaps
- **Type:** Success
- **Priority:** High
- **Given** Galletas de avena with 480 kcal, 6 g protein and no carbohydrates or fat
- **When** the member looks up it
- **Then** the response has complete false, missing carbs and fat and no invented values, and the web labels it «Datos incompletos» and offers only Completar y guardar
- **Verification:** Backend: Automated · Web: Automated


#### OFF-023 · Values that do not add up are flagged
- **Type:** Success
- **Given** a product with 900 kcal, 10 g protein, 10 g carbohydrates and 5 g fat and the Avena integral with 372 kcal
- **When** the member looks up both
- **Then** the first has coherence_warning true because 900 differs from 125 by more than 20 %, the second false because 372 differs from 351.8 by 5.4 %, and the web warns «Los datos no cuadran» only on the first
- **Verification:** Backend: Automated · Web: Automated

### OFF-R06 · Local corrected copy
- **Statement:** The member MUST be able to save a product as a copy of their own, optionally with corrected values, whose values the server takes from the product and the member's corrections only; the copy MUST carry source off, the brand and the barcode, MUST be editable and deletable like any food without changing the cached product, MUST NOT be rewritten by later changes in the service, MUST be unique per member and barcode, and MUST NOT be saved while a required macro is missing.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/off/saved.py:38 · save
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/OffCopyForm.tsx:6 · OffCopyForm



#### OFF-024 · A product is saved as a local copy
- **Type:** Success
- **Priority:** High
- **Given** Avena integral looked up and no copy yet
- **When** the member saves it
- **Then** the response is 201 with name Avena integral, brand Marca Ejemplo, barcode 8410000001013, basis g, 372 kcal, 13.5 g protein, 58.7 g carbohydrates, 7 g fat, 10 g fiber, serving 40 and source off, it is listed in the member's foods and the cached product is unchanged
- **Verification:** Backend: Automated


#### OFF-025 · A copy is saved with corrected values and stays editable
- **Type:** Success
- **Given** Avena integral looked up
- **When** the member saves it with kcal 380 and serving_size 50 and later edits the copy to 385 kcal
- **Then** the copy has 380 kcal and serving 50 with the other values from the product, the edit answers 200 keeping source off and the barcode, and the service is not called again
- **Verification:** Backend: Automated · Web: Automated


#### OFF-026 · A product with missing macros is saved only with corrections
- **Type:** Failure
- **Given** Galletas de avena without carbohydrates and fat
- **When** the member saves it with no corrections and then with carbs 70 and fat 20
- **Then** the first answers 422 invalid_food with fields carbs and fat and creates nothing, the second answers 201, and the web form opens with the known values filled and the missing fields marked
- **Verification:** Backend: Automated · Web: Automated


#### OFF-027 · A product is saved once per member
- **Type:** Failure
- **Given** a member with a copy of 8410000001013
- **When** the member saves the same code again and another member saves it
- **Then** the first answers 409 food_exists with the id of the copy and the second gets their own copy
- **Verification:** Backend: Automated


#### OFF-028 · Saving needs the product from the cache or the service
- **Type:** Failure
- **Given** a code not in the cache and a service that is down, and another code cached 2 hours ago
- **When** the member saves each
- **Then** the first answers 503 off_unavailable and creates nothing, and the second is saved from the cache
- **Verification:** Backend: Automated


#### OFF-029 · A saved product is logged with a computed snapshot
- **Type:** Success
- **Priority:** High
- **Given** the copy of Avena integral
- **When** the member saves it with Guardar y añadir al día and logs 50 g in Desayuno for today
- **Then** the entry is 186 kcal, 6.75 g protein, 29.35 g carbohydrates, 3.5 g fat and 5 g fiber with source manual, and editing the copy to 400 kcal afterwards leaves the entry unchanged
- **Verification:** Backend: Automated · Web: Automated


#### OFF-030 · A copy belongs to its member
- **Type:** Failure
- **Given** a copy of one member
- **When** another member reads, edits or deletes it by id
- **Then** each answers 404 and it is absent from their food list
- **Verification:** Backend: Automated

### OFF-R07 · Open Food Facts copies are not ingredients
- **Statement:** A food with source off MUST NOT be accepted as a recipe ingredient and the recipe editor MUST NOT offer it, explaining that a manual food with the same values can be used instead.
- **Evidence** (internal):
  - fitos-backend@c3513108e61646f1052db47302b1855d3823340e app/nutrition/recipes.py:51 · _ingredients
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/RecipeEditor.tsx:17 · RecipeEditor



#### OFF-031 · A copy cannot be a recipe ingredient
- **Type:** Failure
- **Given** a copy with source off and a manual food
- **When** the member saves a recipe with the copy and then with the manual food
- **Then** the first answers 422 invalid_ingredients, the second is created, and the recipe editor lists only manual foods with «Los alimentos de Open Food Facts no se pueden usar en recetas; crea un alimento manual con sus valores»
- **Verification:** Backend: Automated · Web: Automated

### OFF-R08 · Open Food Facts in Añadir alimento
- **Statement:** Añadir alimento MUST offer «Mis alimentos» and «Open Food Facts» as tabs that the arrow keys move between and that each control their panel, with a search by name or brand and a field for the barcode in the second, keep creating a manual food always visible, show the ways to log (Buscar alimento, Crear alimento manual, Entrada rápida) as one segmented control, show loading, empty, not found, unavailable and saved states, show for each product its name, brand, values per 100 and source, open a detail from which the member saves it and adds it to the day, and when the service is unavailable keep the member's own foods working and offer a retry only after the wait.
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/AddFood.tsx:24 · AddFood
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/OffSearch.tsx:9 · OffSearch

#### OFF-032 · The add food screen offers Mis alimentos and Open Food Facts
- **Type:** Success
- **Priority:** High
- **Given** the member opens Añadir alimento
- **When** the member selects each tab
- **Then** Mis alimentos is selected by default, Open Food Facts offers the search field, a Buscar button and the code field, and Crear alimento manual is visible in both
- **Verification:** Web: Automated


#### OFF-033 · The search shows loading and then its results
- **Type:** Success
- **Given** the Open Food Facts tab
- **When** the member submits «avena» and the answer arrives with 3 products
- **Then** Buscando en Open Food Facts… shows while waiting and then each row shows the name, the brand, the kcal per 100 g or ml, the serving when present and the source Open Food Facts, with incomplete products labeled
- **Verification:** Web: Automated


#### OFF-034 · The product detail shows its values and actions
- **Type:** Success
- **Priority:** High
- **Given** the result Avena integral and the incomplete Galletas de avena
- **When** the member opens each detail
- **Then** the first shows name, brand, basis, kcal, protein, carbohydrates, fat, fiber, serving, the source link and the attribution and offers Guardar y añadir al día and Corregir y guardar, and the second shows what is missing and offers only Completar y guardar
- **Verification:** Web: Automated


#### OFF-035 · More results are appended
- **Type:** Success
- **Given** a search with 45 products
- **When** the member scrolls to the end of the 20 first and chooses Ver más
- **Then** the next 20 are appended without losing the first ones and the button disappears when has_more is false
- **Verification:** Web: Automated


#### OFF-036 · A code that is not found offers a manual food
- **Type:** Failure
- **Given** the member typed 8412345678905 and the service does not have it
- **When** the lookup answers not found
- **Then** the web says «No hemos encontrado ese código» and offers Crear alimento manual with the barcode noted, and creating it opens the manual form
- **Verification:** Web: Automated


#### OFF-037 · The search screens work at every width and theme
- **Type:** Success
- **Given** the Open Food Facts search, the detail and the copy form
- **When** the person opens them at 390, 768 and 1280 px in light and dark and at 200 % zoom
- **Then** nothing overflows, every action is at least 44 px, the states are legible and the focus order follows the screen
- **Verification:** Web: Manual


#### OFF-054 · The sources are tabs and the ways to log a segmented control
- **Type:** Success
- **Given** Añadir alimento
- **When** the member focuses «Mis alimentos», presses the right and left arrows, and selects Entrada rápida in the ways to log
- **Then** the arrows move the selection between the two tabs, each tab controls its own panel by aria-controls and the selected one is the only one in the tab order, and the ways to log are one segmented control with the selected one pressed and no button styled as primary by its position
- **Verification:** Web: Automated

### OFF-R09 · Open Food Facts attribution
- **Statement:** The text «Datos de Open Food Facts (ODbL)» with a link to the source MUST be visible in the detail of an Open Food Facts product, in the quantity step and the detail of a copy with source off, and in Ajustes > Datos y privacidad.
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/FoodAttribution.tsx:4 · FoodAttribution
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/account/DataPrivacy.tsx:3 · DataPrivacy



#### OFF-038 · The attribution shows on Open Food Facts foods only
- **Type:** Success
- **Priority:** High
- **Given** an Open Food Facts product and a copy with source off and a manual food
- **When** the member opens the product detail, the quantity step of each food and the food detail
- **Then** the product and the copy show «Datos de Open Food Facts (ODbL)» with the link and the manual food shows none
- **Verification:** Web: Automated


#### OFF-039 · Ajustes shows the attribution
- **Type:** Success
- **Given** a signed-in member
- **When** the member opens Ajustes > Datos y privacidad
- **Then** the text «Datos de Open Food Facts (ODbL)» and its link to the source and the licence are shown
- **Verification:** Web: Automated

### OFF-R10 · Barcode scanning on the device
- **Statement:** Where the browser offers BarcodeDetector with EAN-13, EAN-8 and UPC-A, in a secure context and on a touch device, the member MUST be able to scan a code with the camera only after tapping Escanear código; the scanner sheet MUST show a framing reticle and a starting indicator until the camera runs, show a camera failure inside the sheet with the typed-code fallback, and close from its backdrop; frames MUST be decoded on the device with no third-party library, only a code with a valid check digit MUST be accepted, only its digits MUST be sent, no image MUST be uploaded or kept, and the camera MUST stop when a code is read, the sheet closes or the screen is left.
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/scan.ts:23 · scanSupport
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/scan.ts:17 · validGtin
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/ScanSheet.tsx:8 · ScanSheet

#### OFF-040 · The camera reads a code after an explicit tap
- **Type:** Success
- **Priority:** High
- **Given** a touch device in a secure context whose browser offers BarcodeDetector with ean_13, ean_8 and upc_a
- **When** the member taps Escanear código and the camera sees 8410000001013
- **Then** the camera is requested only after the tap, the preview and a hint show, the lookup runs for the digits 8410000001013, the detail opens and every camera track is stopped
- **Verification:** Web: Automated · Web: Manual


#### OFF-041 · Only the digits of the code are sent
- **Type:** Success
- **Priority:** High
- **Given** a scan that reads 8410000001013
- **When** the lookup runs
- **Then** the only request is the lookup of the digits, no frame, blob or canvas data is sent or written to storage, and no third-party scanning script is loaded
- **Verification:** Web: Automated


#### OFF-042 · A read with a wrong check digit is ignored
- **Type:** Failure
- **Given** a scan that first reads 8410000001014 and then 8410000001013
- **When** the detector reports both
- **Then** the first is ignored and scanning continues, the second is accepted
- **Verification:** Web: Automated


#### OFF-043 · The camera always stops
- **Type:** Success
- **Given** an open scan sheet
- **When** the member closes it, then opens it and leaves the screen, then opens it and a code is read
- **Then** in each case every camera track is stopped and nothing keeps running
- **Verification:** Web: Automated


#### OFF-044 · A real phone scans a real product
- **Type:** Success
- **Given** a phone with Chrome on Android served over HTTPS with a trusted certificate and a packaged product
- **When** the person taps Escanear código and points at the barcode
- **Then** the code is read within a few seconds and the detail of the product opens, and over plain HTTP the page explains that the camera is not available and typing works
- **Verification:** Web: Manual


#### OFF-055 · The scanner sheet shows its states
- **Type:** Success
- **Given** a supported touch browser whose camera takes a moment to start, and one whose camera fails
- **When** the member taps Escanear código, waits, and in the second taps it and then the backdrop
- **Then** the first sheet shows a starting indicator and then the reticle over the video, the second shows the failure inside the sheet with the typed-code field, and the backdrop closes it and stops the camera
- **Verification:** Web: Automated

### OFF-R11 · Typed barcode and scan fallbacks
- **Statement:** Typing the code MUST always be available; when the browser has no BarcodeDetector, the page is not a secure context, the device has no touch screen, the camera permission is denied or no camera exists, the scan button MUST NOT be offered or MUST explain why, the typed field MUST be usable, and a code that cannot be read within 20 seconds MUST be explained without blocking the add flow.
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/ScanSheet.tsx:8 · ScanSheet
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/nutrition/scan.ts:3 · scanReasons



#### OFF-045 · A typed code is cleaned of spaces and hyphens
- **Type:** Success
- **Given** the Open Food Facts tab with the code field
- **When** the member types « 841-000 0001013 » and presses Enter
- **Then** the web removes spaces and hyphens, looks up 8410000001013 and opens its detail
- **Verification:** Web: Automated


#### OFF-046 · A denied camera falls back to typing
- **Type:** Failure
- **Priority:** High
- **Given** a device where the member denies the camera permission
- **When** the member taps Escanear código
- **Then** the web says «No tenemos permiso para usar la cámara. Escribe el código.», focuses the code field and the add flow keeps working
- **Verification:** Web: Automated


#### OFF-047 · An unsupported browser or page falls back to typing
- **Type:** Failure
- **Priority:** High
- **Given** a browser without BarcodeDetector, a page that is not a secure context and a device without a camera
- **When** the member opens the Open Food Facts tab on each
- **Then** no scan button is offered, the page says why in one line and the typed field works
- **Verification:** Web: Automated


#### OFF-048 · Desktop offers only the typed code
- **Type:** Success
- **Given** a desktop browser with a mouse pointer that offers BarcodeDetector
- **When** the member opens the Open Food Facts tab
- **Then** only the typed code field is offered and no camera is requested
- **Verification:** Web: Automated


#### OFF-049 · An unreadable code is explained without blocking
- **Type:** Failure
- **Given** an open scan that reads nothing for 20 seconds
- **When** the time passes
- **Then** the sheet says «No se puede leer el código. Prueba con más luz o escríbelo.», keeps the typed field and can be closed
- **Verification:** Web: Automated

### OFF-R12 · HTTPS and configuration documentation
- **Statement:** The fitos-infra README MUST explain how to serve FitOS over HTTPS with mkcert or on localhost so a phone can use the camera, state that typed codes work without it, and document FITOS_OFF_BASE_URL with its default, and compose MUST pass it to the backend with the real service as default.
- **Evidence** (internal):
  - fitos-infra@84d110ee8cba832751df461fbda02203daa40cd3 compose.yaml:15 · backend.environment.FITOS_OFF_BASE_URL
  - fitos-infra@84d110ee8cba832751df461fbda02203daa40cd3 README.md:42



#### OFF-050 · HTTPS and the service URL are documented
- **Type:** Success
- **Given** the fitos-infra README and compose file
- **When** the person follows the HTTPS steps with mkcert on a phone and runs docker compose config
- **Then** the page loads over HTTPS with a trusted certificate, the README states that typed codes work without it, documents FITOS_OFF_BASE_URL with its default https://world.openfoodfacts.org and the compose output passes it to the backend
- **Verification:** Infra: Manual

### OFF-R13 · Design gates for Open Food Facts
- **Statement:** The Open Food Facts search with its detail and the barcode scan with its fallbacks MUST each have an accepted concept at 390 and 1280 px in light and dark that reuses the shell patterns, shows empty, loading, error, unavailable and saved states, drafts Spanish copy at final length and records any deviation from DESIGN.md.
- **Evidence** (internal): fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 docs/design/concepts/10de/manifest.json:1


#### OFF-051 · The search screens have an accepted concept
- **Type:** Success
- **Given** the Open Food Facts search screens, each with its concept file
- **When** the person reviews the search, detail, copy form and Ajustes attribution concept against the design gates
- **Then** it meets the gates, reuses the shell patterns, shows empty, loading, error, unavailable and saved states and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual

#### OFF-052 · The scan screens have an accepted concept
- **Type:** Success
- **Given** the barcode scan screens, each with its concept file
- **When** the person reviews the barcode scan concept against the design gates
- **Then** it shows the permission, scanning, unreadable, unsupported and denied states with the typed field, meets the gates and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Manual

## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.8.0 | v0.8.0 | Delivery | OFF-001, OFF-002, OFF-003, OFF-004, OFF-005, OFF-006, OFF-007, OFF-008, OFF-009, OFF-010, OFF-011, OFF-012, OFF-013, OFF-014, OFF-015, OFF-016, OFF-017, OFF-018, OFF-019, OFF-020, OFF-021, OFF-022, OFF-023, OFF-024, OFF-025, OFF-026, OFF-027, OFF-028, OFF-029, OFF-030, OFF-031, OFF-032, OFF-033, OFF-034, OFF-035, OFF-036, OFF-037, OFF-038, OFF-039, OFF-040, OFF-041, OFF-042, OFF-043, OFF-044, OFF-045, OFF-046, OFF-047, OFF-048, OFF-049, OFF-050, OFF-051, OFF-052, OFF-053, OFF-R01, OFF-R02, OFF-R03, OFF-R04, OFF-R05, OFF-R06, OFF-R07, OFF-R08, OFF-R09, OFF-R10, OFF-R11, OFF-R12, OFF-R13 |
| v0.9.2 | v0.9.2 | Delivery | OFF-039, OFF-051, OFF-052, OFF-R01, OFF-R05 |
| v0.10.0 | v0.10.0 | Delivery | OFF-054, OFF-055, OFF-R08, OFF-R10 |
