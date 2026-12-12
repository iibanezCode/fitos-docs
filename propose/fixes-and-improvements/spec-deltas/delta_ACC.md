# ACC — Accounts

## ACC

### ACC-R06 · Decimal entry with comma or point
- **Delta:** new
- **Statement:** Every numeric field of the web that takes a decimal value (weight and load of the logger, body weight and measurements, cardio distance, food and recipe quantities and servings, and nutrition targets) MUST accept the comma and the point as the decimal separator whatever the language of the browser, through one shared parser, MUST show the value back with the decimal comma and MUST reject any other text with a message in Spanish; integer fields MUST keep a numeric keypad.

#### ACC-016 · The shared parser accepts comma and point
- **Delta:** new
- **Requirement:** ACC-R06
- **Type:** Success
- **Priority:** High
- **Given** the shared decimal parser
- **When** it reads «52,5», «52.5», « 52,5 », «52,», «1.234,5» and «5,2,1» and «abc»
- **Then** «52,5», «52.5» and « 52,5 » give 52.5, «52,» gives 52, «1.234,5» gives 1234.5, and «5,2,1» and «abc» are rejected
- **Verification:** Web: Automated

#### ACC-017 · Every decimal field takes a comma
- **Delta:** new
- **Requirement:** ACC-R06
- **Type:** Success
- **Priority:** High
- **Given** a browser in en-US and the fields weight and reps of the logger, body weight, a measurement, the cardio distance, a food quantity, the servings of a recipe and a nutrition target
- **When** the member types «52,5» in each decimal field and saves
- **Then** each field is a text field with a decimal keypad, accepts the comma, stores 52.5, shows «52,5» back and shows a message in Spanish for «5,2,1», while reps and sets stay integer fields
- **Verification:** Web: Automated
