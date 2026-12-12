# AUT — Authentication

## AUT

#### AUT-005 · An expired or used link is recoverable
- **Delta:** modified
- **Requirement:** AUT-R02
- **Type:** Failure
- **Priority:** High
- **Given** a verification token that is expired or already used, and a new token received by email
- **When** the visitor opens the used link and then opens the new link once from the email in a regular browser
- **Then** the used link answers 410 token_expired_or_used and the web offers to resend the link, and the new link sends one request, answers 200 and shows «Correo confirmado»
- **Verification:** Backend: Automated · Web: Manual
