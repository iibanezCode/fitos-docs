# ACC — Onboarding and settings

## 4. Functional requirements


### ACC-R01 · Onboarding
- **Statement:** Onboarding MUST ask only for the display name and finish when it is first saved, take the timezone from the browser with Europe/Madrid as fallback, and default to kg, es-ES and the light theme.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/auth/deps.py:39 · onboarded
  - fitos-web@fd31e13cfb3daf73e0c12253b8109a4e156a18b6 app/account/Onboarding.tsx:9 · Onboarding



#### ACC-001 · Saving the display name completes onboarding
- **Type:** Success
- **Priority:** High
- **Given** a verified member who is not onboarded
- **When** the member saves a display name
- **Then** GET /api/auth/me reports onboarded true and the web opens Hoy
- **Verification:** Backend: Automated · Web: Manual


#### ACC-002 · A blank display name is rejected
- **Type:** Failure
- **Given** a verified member who is not onboarded
- **When** the member saves a blank name
- **Then** the response is 422 and the member stays in onboarding
- **Verification:** Backend: Automated


#### ACC-003 · A missing or invalid browser zone falls back to Madrid
- **Type:** Success
- **Given** a browser that reports no timezone or one that is not IANA
- **When** the member finishes onboarding
- **Then** the saved timezone is Europe/Madrid
- **Verification:** Web: Automated


#### ACC-004 · New profiles get the defaults
- **Type:** Success
- **Given** a member who just finished onboarding
- **When** the profile is read
- **Then** units are kg, locale is es-ES and theme is light
- **Verification:** Backend: Automated

### ACC-R02 · Profile and units
- **Statement:** Perfil MUST let the member change display name, timezone and units; weights MUST be stored in kg and shown in the chosen unit; the web MUST warn before saving a timezone change.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/me/profile.py:22 · update_profile
  - fitos-web@fd31e13cfb3daf73e0c12253b8109a4e156a18b6 app/account/ProfileForm.tsx:22 · ProfileForm



#### ACC-005 · The member updates the profile
- **Type:** Success
- **Given** a signed-in member
- **When** the member saves a new name, timezone and unit
- **Then** the response is 200 and the profile returns the new values
- **Verification:** Backend: Automated


#### ACC-006 · An unknown timezone is rejected
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves a timezone that is not IANA
- **Then** the response is 422 and the profile is unchanged
- **Verification:** Backend: Automated


#### ACC-007 · Pounds are shown and kilograms stored
- **Type:** Success
- **Given** a member whose unit is lb
- **When** the member logs a set of 45 lb
- **Then** the API receives about 20.41 kg and the screen shows 45 lb
- **Verification:** Web: Automated


#### ACC-008 · A timezone change warns before saving
- **Type:** Success
- **Given** a member in Ajustes > Perfil
- **When** the member changes the timezone and presses save
- **Then** a warning that weeks and dates will be recalculated appears before the change is saved
- **Verification:** Web: Manual

### ACC-R03 · Theme
- **Statement:** Preferencias MUST let the member choose the light or dark theme and keep it across sessions.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/me/profile.py:36 · update_preferences
  - fitos-web@fd31e13cfb3daf73e0c12253b8109a4e156a18b6 app/account/Preferences.tsx:9 · Preferences



#### ACC-009 · The theme choice is kept
- **Type:** Success
- **Given** a signed-in member
- **When** the member chooses the dark theme
- **Then** the response is 200, the profile returns dark and the web applies it on the next visit
- **Verification:** Backend: Automated · Web: Manual

### ACC-R04 · Security
- **Statement:** Seguridad MUST let the member change the password keeping the current session and revoking the others, and list and end sessions.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/me/security.py:25 · change_password
  - fitos-web@fd31e13cfb3daf73e0c12253b8109a4e156a18b6 app/account/Security.tsx:5 · Security


#### ACC-010 · Changing the password revokes the other sessions
- **Type:** Success
- **Priority:** High
- **Given** a member with two signed-in sessions
- **When** the member changes the password from the first
- **Then** the response is 204, the first session still works and the second answers 401
- **Verification:** Backend: Automated


#### ACC-011 · A wrong current password is refused
- **Type:** Failure
- **Given** a signed-in member
- **When** the member changes the password with a wrong current password
- **Then** the response is 403 wrong_current_password and nothing changes
- **Verification:** Backend: Automated


#### ACC-012 · The member ends another session
- **Type:** Success
- **Given** a member with two signed-in sessions
- **When** the member ends the other session from the list
- **Then** the response is 204, the list marks the current one and the ended one answers 401
- **Verification:** Backend: Automated


#### ACC-013 · Data and privacy entries are honest about availability
- **Type:** Success
- **Given** a member in Ajustes
- **When** the member opens Datos y privacidad
- **Then** each entry that is not yet available says so
- **Verification:** Web: Manual



### ACC-R05 · Spanish number format for weights and volumes
- **Statement:** Every weight and volume the web shows in kg or lb MUST use the Spanish format, with a comma as the decimal separator, at most one decimal and a dot as the thousands separator from five digits, produced by one shared formatter, so that no screen shows a decimal point.
- **Evidence** (internal):
  - fitos-web@7bd82e73bd49fe25e8aab4d21a616444ae587e33 app/account/units.ts:7 · formatNumber
  - fitos-web@7bd82e73bd49fe25e8aab4d21a616444ae587e33 app/account/units.ts:8 · formatWeight


#### ACC-014 · Weights and volumes use the decimal comma
- **Type:** Success
- **Priority:** High
- **Given** weights of 83.8 kg and 80 kg, volumes of 5837 kg, 16716 kg and 29961.3 kg, and the same figures for a member who shows lb
- **When** the shared formatter renders them
- **Then** in kg they read «83,8 kg», «80 kg», «5837 kg», «16.716 kg» and «29.961,3 kg», in lb they keep at most one decimal with a comma, and none contains a decimal point
- **Verification:** Web: Automated

#### ACC-015 · Every screen shows the Spanish format
- **Type:** Success
- **Given** a member with sessions, records, an exercise progression and a weekly volume whose figures have decimals or five digits
- **When** the member opens Entreno, Progreso with the Entreno segment, a session detail, the history and Hoy
- **Then** the records, the chart summaries and axes, the tables, the week summary, the session detail, the history and the Hoy tiles show weights and volumes with the decimal comma and, from five digits, the dot as thousands separator, and none shows a decimal point
- **Verification:** Web: Manual

### ACC-R06 · Decimal entry with comma or point
- **Statement:** Every numeric field of the web that takes a decimal value (weight and load of the logger, body weight and measurements, cardio distance, food and recipe quantities and servings, and nutrition targets) MUST accept the comma and the point as the decimal separator whatever the language of the browser, through one shared parser, MUST show the value back with the decimal comma and MUST reject any other text with a message in Spanish; integer fields MUST keep a numeric keypad.
- **Evidence** (internal):
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/shared/decimal.ts:7 · parseDecimal
  - fitos-web@49474c98fa8292fa4371a8fe966d6f043baaa396 app/shared/DecimalInput.tsx:7 · DecimalInput


#### ACC-016 · The shared parser accepts comma and point
- **Type:** Success
- **Priority:** High
- **Given** the shared decimal parser
- **When** it reads «52,5», «52.5», « 52,5 », «52,», «1.234,5» and «5,2,1» and «abc»
- **Then** «52,5», «52.5» and « 52,5 » give 52.5, «52,» gives 52, «1.234,5» gives 1234.5, and «5,2,1» and «abc» are rejected
- **Verification:** Web: Automated


#### ACC-017 · Every decimal field takes a comma
- **Type:** Success
- **Priority:** High
- **Given** a browser in en-US and the fields weight and reps of the logger, body weight, a measurement, the cardio distance, a food quantity, the servings of a recipe and a nutrition target
- **When** the member types «52,5» in each decimal field and saves
- **Then** each field is a text field with a decimal keypad, accepts the comma, stores 52.5, shows «52,5» back and shows a message in Spanish for «5,2,1», while reps and sets stay integer fields
- **Verification:** Web: Automated

## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.1.0 | v0.1.0 | Delivery | ACC-001, ACC-002, ACC-003, ACC-004, ACC-005, ACC-006, ACC-007, ACC-008, ACC-009, ACC-010, ACC-011, ACC-012, ACC-013, ACC-R01, ACC-R02, ACC-R03, ACC-R04 |
| v0.7.1 | v0.7.1 | Delivery | ACC-014, ACC-015, ACC-R05 |
| v0.9.1 | v0.9.1 | Delivery | ACC-016, ACC-017, ACC-R06 |
| v0.9.2 | v0.9.2 | Delivery | ACC-014, ACC-015 |
