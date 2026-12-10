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


## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.1.0 | v0.1.0 | Delivery | ACC-001, ACC-002, ACC-003, ACC-004, ACC-005, ACC-006, ACC-007, ACC-008, ACC-009, ACC-010, ACC-011, ACC-012, ACC-013, ACC-R01, ACC-R02, ACC-R03, ACC-R04 |
