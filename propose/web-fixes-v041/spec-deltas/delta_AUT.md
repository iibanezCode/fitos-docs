# AUT — Identity and access

## AUT

#### AUT-004 · A valid link verifies the account
- **Delta:** modified
- **Requirement:** AUT-R02
- **Type:** Success
- **Priority:** High
- **Given** an unverified account with a valid token
- **When** the visitor opens the verification link
- **Then** the response is 200 verified, the web shows Correo confirmado after one verification request and the member can sign in
- **Verification:** Backend: Automated · Web: Automated · Web: Manual


#### AUT-005 · An expired or used link is recoverable
- **Delta:** modified
- **Requirement:** AUT-R02
- **Type:** Failure
- **Priority:** High
- **Given** a verification token that is expired or already used
- **When** the visitor opens the link
- **Then** the response is 410 token_expired_or_used and the web offers to resend the link
- **Verification:** Backend: Automated · Web: Manual
