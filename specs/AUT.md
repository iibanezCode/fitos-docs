# AUT — Identity and access

## 4. Functional requirements


### AUT-R01 · Register an account
- **Statement:** Registration MUST answer identically for a new and an existing email, send a verification link only for a new account, and require a password of at least 12 characters with no composition rules.
- **Evidence** (internal): fitos-backend@42ccc7c889feb60cb0bea369f731f02d8ba3489b app/auth/registration.py:14 · register



#### AUT-001 · A new email gets the check-your-email response
- **Type:** Success
- **Priority:** High
- **Given** no account exists for an email
- **When** a visitor registers with that email and a 12-character password
- **Then** the response is 202 check_email, one single-use verification email reaches Mailpit and the web shows check-your-email
- **Verification:** Backend: Automated


#### AUT-002 · An existing email gets the same response
- **Type:** Failure
- **Priority:** High
- **Given** an account exists for an email
- **When** a visitor registers again with that email
- **Then** the response is identical to a new registration, no second account is created and the existing owner is not revealed
- **Verification:** Backend: Automated


#### AUT-003 · A short password is rejected
- **Type:** Failure
- **Given** a visitor on the register form
- **When** they submit a password of 11 characters
- **Then** the response is 422 password_too_short, no account is created and the form shows the error
- **Verification:** Backend: Automated · Web: Manual

### AUT-R02 · Verify the email
- **Statement:** A verification token MUST be single-use, hashed at rest and short-lived, and an expired or used token MUST leave the visitor in a recoverable state.
- **Evidence** (internal): fitos-backend@42ccc7c889feb60cb0bea369f731f02d8ba3489b app/auth/registration.py:31 · verify



#### AUT-004 · A valid link verifies the account
- **Type:** Success
- **Priority:** High
- **Given** an unverified account with a valid token
- **When** the visitor opens the verification link
- **Then** the response is 200 verified and the member can sign in
- **Verification:** Backend: Automated


#### AUT-005 · An expired or used link is recoverable
- **Type:** Failure
- **Priority:** High
- **Given** a verification token that is expired or already used, and a new token received by email
- **When** the visitor opens the used link and then opens the new link once from the email in a regular browser
- **Then** the used link answers 410 token_expired_or_used and the web offers to resend the link, and the new link sends one request, answers 200 and shows «Correo confirmado»
- **Verification:** Backend: Automated · Web: Manual

#### AUT-006 · Resending is limited by a cooldown
- **Type:** Failure
- **Given** a verification link was just resent for an email
- **When** the visitor asks to resend again before the cooldown ends
- **Then** the response is 429 resend_cooldown with retry_after_s
- **Verification:** Backend: Automated

### AUT-R03 · Sign in
- **Statement:** Sign in MUST create an HttpOnly, SameSite=Lax session cookie for a verified member, answer with generic errors, and limit attempts to 5 per minute per IP and email.
- **Evidence** (internal): fitos-backend@42ccc7c889feb60cb0bea369f731f02d8ba3489b app/auth/sessions.py:15 · login



#### AUT-007 · A verified member signs in
- **Type:** Success
- **Priority:** High
- **Given** a verified account
- **When** the member signs in with the right credentials
- **Then** the response is 200 with the member and the session cookie is HttpOnly and SameSite=Lax
- **Verification:** Backend: Automated


#### AUT-008 · Wrong credentials give a generic error
- **Type:** Failure
- **Priority:** High
- **Given** an account and an unknown email
- **When** each is used to sign in with a wrong password
- **Then** both answer 401 invalid_credentials with the same body
- **Verification:** Backend: Automated


#### AUT-009 · An unverified account cannot sign in
- **Type:** Failure
- **Given** an account whose email is not verified
- **When** the member signs in with the right credentials
- **Then** the response is 403 email_unverified and no session is created
- **Verification:** Backend: Automated


#### AUT-010 · The sixth attempt in a minute is limited
- **Type:** Failure
- **Priority:** High
- **Given** five failed sign-in attempts in one minute from one IP for one email
- **When** a sixth attempt is made in the same minute
- **Then** the response is 429 rate_limited
- **Verification:** Backend: Automated

### AUT-R04 · Sign out and require a session
- **Statement:** Sign out MUST clear the cookie and end the session, and every authenticated route MUST answer 401 without a valid session.
- **Evidence** (internal): fitos-backend@42ccc7c889feb60cb0bea369f731f02d8ba3489b app/auth/sessions.py:29 · logout



#### AUT-011 · Signing out ends the session
- **Type:** Success
- **Given** a signed-in member
- **When** the member signs out
- **Then** the response is 204, the cookie is cleared and GET /api/auth/me then answers 401
- **Verification:** Backend: Automated


#### AUT-012 · An authenticated route needs a session
- **Type:** Failure
- **Given** a caller without a valid session
- **When** it requests an authenticated route
- **Then** the response is 401
- **Verification:** Backend: Automated

### AUT-R05 · Reset the password
- **Statement:** Forgot-password MUST answer identically for any email, reset tokens MUST be single-use, hashed at rest and short-lived, and a reset MUST revoke every session of the member.
- **Evidence** (internal): fitos-backend@42ccc7c889feb60cb0bea369f731f02d8ba3489b app/auth/password_reset.py:13 · forgot


#### AUT-013 · Forgot password answers the same for any email
- **Type:** Failure
- **Given** one registered and one unknown email
- **When** each is submitted to forgot-password
- **Then** both answer 202 with the same body
- **Verification:** Backend: Automated


#### AUT-014 · A reset sets the password and revokes every session
- **Type:** Success
- **Priority:** High
- **Given** a member with two signed-in sessions and a valid reset token
- **When** the member resets the password
- **Then** the response is 200, the new password works and both earlier sessions answer 401
- **Verification:** Backend: Automated


#### AUT-015 · A used reset link is rejected
- **Type:** Failure
- **Given** a reset token already used
- **When** it is used again
- **Then** the response is 410 token_expired_or_used
- **Verification:** Backend: Automated


## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.1.0 | v0.1.0 | Delivery | AUT-001, AUT-002, AUT-003, AUT-004, AUT-005, AUT-006, AUT-007, AUT-008, AUT-009, AUT-010, AUT-011, AUT-012, AUT-013, AUT-014, AUT-015, AUT-R01, AUT-R02, AUT-R03, AUT-R04, AUT-R05 |
| v0.9.1 | v0.9.1 | Delivery | AUT-005 |
