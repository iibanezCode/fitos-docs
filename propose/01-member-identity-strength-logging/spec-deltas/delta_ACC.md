# ACC — Onboarding and settings

## ACC

### ACC-R01 · Onboarding
- **Delta:** new
- **Statement:** Onboarding MUST ask only for the display name and finish when it is first saved, take the timezone from the browser with Europe/Madrid as fallback, and default to kg, es-ES and the light theme.

#### ACC-001 · Saving the display name completes onboarding
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a verified member who is not onboarded
- **When** the member saves a display name
- **Then** GET /api/auth/me reports onboarded true and the web opens Hoy
- **Verification:** Backend: Automated · Web: Manual

#### ACC-002 · A blank display name is rejected
- **Delta:** new
- **Type:** Failure
- **Given** a verified member who is not onboarded
- **When** the member saves a blank name
- **Then** the response is 422 and the member stays in onboarding
- **Verification:** Backend: Automated

#### ACC-003 · A missing or invalid browser zone falls back to Madrid
- **Delta:** new
- **Type:** Success
- **Given** a browser that reports no timezone or one that is not IANA
- **When** the member finishes onboarding
- **Then** the saved timezone is Europe/Madrid
- **Verification:** Web: Automated

#### ACC-004 · New profiles get the defaults
- **Delta:** new
- **Type:** Success
- **Given** a member who just finished onboarding
- **When** the profile is read
- **Then** units are kg, locale is es-ES and theme is light
- **Verification:** Backend: Automated

### ACC-R02 · Profile and units
- **Delta:** new
- **Statement:** Perfil MUST let the member change display name, timezone and units; weights MUST be stored in kg and shown in the chosen unit; the web MUST warn before saving a timezone change.

#### ACC-005 · The member updates the profile
- **Delta:** new
- **Type:** Success
- **Given** a signed-in member
- **When** the member saves a new name, timezone and unit
- **Then** the response is 200 and the profile returns the new values
- **Verification:** Backend: Automated

#### ACC-006 · An unknown timezone is rejected
- **Delta:** new
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves a timezone that is not IANA
- **Then** the response is 422 and the profile is unchanged
- **Verification:** Backend: Automated

#### ACC-007 · Pounds are shown and kilograms stored
- **Delta:** new
- **Type:** Success
- **Given** a member whose unit is lb
- **When** the member logs a set of 45 lb
- **Then** the API receives about 20.41 kg and the screen shows 45 lb
- **Verification:** Web: Automated

#### ACC-008 · A timezone change warns before saving
- **Delta:** new
- **Type:** Success
- **Given** a member in Ajustes > Perfil
- **When** the member changes the timezone and presses save
- **Then** a warning that weeks and dates will be recalculated appears before the change is saved
- **Verification:** Web: Manual

### ACC-R03 · Theme
- **Delta:** new
- **Statement:** Preferencias MUST let the member choose the light or dark theme and keep it across sessions.

#### ACC-009 · The theme choice is kept
- **Delta:** new
- **Type:** Success
- **Given** a signed-in member
- **When** the member chooses the dark theme
- **Then** the response is 200, the profile returns dark and the web applies it on the next visit
- **Verification:** Backend: Automated · Web: Manual

### ACC-R04 · Security
- **Delta:** new
- **Statement:** Seguridad MUST let the member change the password keeping the current session and revoking the others, and list and end sessions.

#### ACC-010 · Changing the password revokes the other sessions
- **Delta:** new
- **Type:** Success
- **Priority:** High
- **Given** a member with two signed-in sessions
- **When** the member changes the password from the first
- **Then** the response is 204, the first session still works and the second answers 401
- **Verification:** Backend: Automated

#### ACC-011 · A wrong current password is refused
- **Delta:** new
- **Type:** Failure
- **Given** a signed-in member
- **When** the member changes the password with a wrong current password
- **Then** the response is 403 wrong_current_password and nothing changes
- **Verification:** Backend: Automated

#### ACC-012 · The member ends another session
- **Delta:** new
- **Type:** Success
- **Given** a member with two signed-in sessions
- **When** the member ends the other session from the list
- **Then** the response is 204, the list marks the current one and the ended one answers 401
- **Verification:** Backend: Automated

#### ACC-013 · Data and privacy entries are honest about availability
- **Delta:** new
- **Type:** Success
- **Given** a member in Ajustes
- **When** the member opens Datos y privacidad
- **Then** each entry that is not yet available says so
- **Verification:** Web: Manual
