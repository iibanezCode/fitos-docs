# AUT

## AUT


#### AUT-003 · A short password is rejected
- **Delta:** modified
- **Requirement:** AUT-R01
- **Type:** Failure
- **Given** a visitor on the register form
- **When** they submit a password of 11 characters
- **Then** the response is 422 password_too_short, no account is created and the form shows the error
- **Verification:** Backend: Automated · Web: Automated

#### AUT-005 · An expired or used link is recoverable
- **Delta:** modified
- **Requirement:** AUT-R02
- **Type:** Failure
- **Priority:** High
- **Given** a verification token that is expired or already used, and a new token received by email
- **When** the visitor opens the used link and then opens the new link once from the email in a regular browser
- **Then** the used link answers 410 token_expired_or_used and the web offers to resend the link, and the new link sends one request, answers 200 and shows «Correo confirmado»
- **Verification:** Backend: Automated · Web: Automated
