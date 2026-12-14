# OFF

## OFF


#### OFF-040 · The camera reads a code after an explicit tap
- **Delta:** modified
- **Requirement:** OFF-R10
- **Type:** Success
- **Priority:** High
- **Given** a touch device in a secure context whose browser offers BarcodeDetector with ean_13, ean_8 and upc_a
- **When** the member taps Escanear código and the camera sees 8410000001013
- **Then** the camera is requested only after the tap, the preview and a hint show, the lookup runs for the digits 8410000001013, the detail opens and every camera track is stopped
- **Verification:** Web: Automated

#### OFF-037 · The search screens work at every width and theme
- **Delta:** modified
- **Requirement:** OFF-R08
- **Type:** Success
- **Given** the Open Food Facts search, the detail and the copy form
- **When** the person opens them at 390, 768 and 1280 px in light and dark and at 200 % zoom
- **Then** nothing overflows, every action is at least 44 px, the states are legible and the focus order follows the screen
- **Verification:** Web: Automated

#### OFF-051 · The search screens have an accepted concept
- **Delta:** modified
- **Requirement:** OFF-R13
- **Type:** Success
- **Given** the Open Food Facts search screens, each with its concept file
- **When** the person reviews the search, detail, copy form and Ajustes attribution concept against the design gates
- **Then** it meets the gates, reuses the shell patterns, shows empty, loading, error, unavailable and saved states and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Automated

#### OFF-052 · The scan screens have an accepted concept
- **Delta:** modified
- **Requirement:** OFF-R13
- **Type:** Success
- **Given** the barcode scan screens, each with its concept file
- **When** the person reviews the barcode scan concept against the design gates
- **Then** it shows the permission, scanning, unreadable, unsupported and denied states with the typed field, meets the gates and is listed in DESIGN.md generatedConcepts
- **Verification:** Web: Automated

#### OFF-050 · HTTPS and the service URL are documented
- **Delta:** modified
- **Requirement:** OFF-R12
- **Type:** Success
- **Given** the fitos-infra README and compose file
- **When** the person follows the HTTPS steps with mkcert on a phone and runs docker compose config
- **Then** the page loads over HTTPS with a trusted certificate, the README states that typed codes work without it, documents FITOS_OFF_BASE_URL with its default https://world.openfoodfacts.org and the compose output passes it to the backend
- **Verification:** Infra: Automated · Infra: Manual
