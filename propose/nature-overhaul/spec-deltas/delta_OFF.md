# OFF — Open Food Facts

## OFF

### OFF-R08 · Open Food Facts in Añadir alimento
- **Delta:** modified
- **Statement:** Añadir alimento MUST offer «Mis alimentos» and «Open Food Facts» as tabs that the arrow keys move between and that each control their panel, with a search by name or brand and a field for the barcode in the second, keep creating a manual food always visible, show the ways to log (Buscar alimento, Crear alimento manual, Entrada rápida) as one segmented control, show loading, empty, not found, unavailable and saved states, show for each product its name, brand, values per 100 and source, open a detail from which the member saves it and adds it to the day, and when the service is unavailable keep the member's own foods working and offer a retry only after the wait.

### OFF-R10 · Barcode scanning on the device
- **Delta:** modified
- **Statement:** Where the browser offers BarcodeDetector with EAN-13, EAN-8 and UPC-A, in a secure context and on a touch device, the member MUST be able to scan a code with the camera only after tapping Escanear código; the scanner sheet MUST show a framing reticle and a starting indicator until the camera runs, show a camera failure inside the sheet with the typed-code fallback, and close from its backdrop; frames MUST be decoded on the device with no third-party library, only a code with a valid check digit MUST be accepted, only its digits MUST be sent, no image MUST be uploaded or kept, and the camera MUST stop when a code is read, the sheet closes or the screen is left.

#### OFF-054 · The sources are tabs and the ways to log a segmented control
- **Delta:** new
- **Requirement:** OFF-R08
- **Type:** Success
- **Given** Añadir alimento
- **When** the member focuses «Mis alimentos», presses the right and left arrows, and selects Entrada rápida in the ways to log
- **Then** the arrows move the selection between the two tabs, each tab controls its own panel by aria-controls and the selected one is the only one in the tab order, and the ways to log are one segmented control with the selected one pressed and no button styled as primary by its position
- **Verification:** Web: Automated

#### OFF-055 · The scanner sheet shows its states
- **Delta:** new
- **Requirement:** OFF-R10
- **Type:** Success
- **Given** a supported touch browser whose camera takes a moment to start, and one whose camera fails
- **When** the member taps Escanear código, waits, and in the second taps it and then the backdrop
- **Then** the first sheet shows a starting indicator and then the reticle over the video, the second shows the failure inside the sheet with the typed-code field, and the backdrop closes it and stops the camera
- **Verification:** Web: Automated
