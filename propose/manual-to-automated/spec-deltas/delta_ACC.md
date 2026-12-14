# ACC

## ACC

### ACC-R06 · Decimal entry with comma or point
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** Every numeric field of the web that takes a decimal value (weight and load of the logger, body weight and measurements, cardio distance, food and recipe quantities and servings, and nutrition targets) MUST accept the comma and the point as the decimal separator whatever the language of the browser, through one shared parser, MUST show the value back with the decimal comma and MUST reject any other text with a message in Spanish; integer fields MUST keep a numeric keypad.
- **Evidence** (internal):
  - fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/shared/decimal.ts:7 · parseDecimal
  - fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/ui/DecimalInput.tsx:7 · DecimalInput

#### ACC-001 · Saving the display name completes onboarding
- **Delta:** modified
- **Requirement:** ACC-R01
- **Type:** Success
- **Priority:** High
- **Given** a verified member who is not onboarded
- **When** the member saves a display name
- **Then** GET /api/auth/me reports onboarded true and the web opens Hoy
- **Verification:** Backend: Automated · Web: Automated

#### ACC-008 · A timezone change warns before saving
- **Delta:** modified
- **Requirement:** ACC-R02
- **Type:** Success
- **Given** a member in Ajustes > Perfil
- **When** the member changes the timezone and presses save
- **Then** a warning that weeks and dates will be recalculated appears before the change is saved
- **Verification:** Web: Automated

#### ACC-009 · The theme choice is kept
- **Delta:** modified
- **Requirement:** ACC-R03
- **Type:** Success
- **Given** a signed-in member
- **When** the member chooses the dark theme
- **Then** the response is 200, the profile returns dark and the web applies it on the next visit
- **Verification:** Backend: Automated · Web: Automated

#### ACC-013 · Data and privacy entries are honest about availability
- **Delta:** modified
- **Requirement:** ACC-R04
- **Type:** Success
- **Given** a member in Ajustes
- **When** the member opens Datos y privacidad
- **Then** each entry that is not yet available says so
- **Verification:** Web: Automated

#### ACC-015 · Every screen shows the Spanish format
- **Delta:** modified
- **Requirement:** ACC-R05
- **Type:** Success
- **Given** a member with sessions, records, an exercise progression and a weekly volume whose figures have decimals or five digits
- **When** the member opens Entreno, Progreso with the Entreno segment, a session detail, the history and Hoy
- **Then** the records, the chart summaries and axes, the tables, the week summary, the session detail, the history and the Hoy tiles show weights and volumes with the decimal comma and, from five digits, the dot as thousands separator, and none shows a decimal point
- **Verification:** Web: Automated
