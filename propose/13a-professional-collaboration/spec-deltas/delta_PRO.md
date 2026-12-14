# PRO — Professional collaboration

## PRO

### PRO-R01 · Feature flag and activation
- **Delta:** new
- **Statement:** The professional collaboration surface MUST be off unless the environment flag `FITOS_PROFESSIONAL_ENABLED` is `true`, off by default; while it is off every professional route, invitation route and member consent route MUST answer the same safe `404 not_found`, the web MUST show neither the member section nor `/pro`, and no seed, email or audit event of the module is produced.

#### PRO-001 · Every professional route is a safe not-found while the flag is off
- **Delta:** new
- **Requirement:** PRO-R01
- **Type:** Failure
- **Priority:** High
- **Given** the flag off, a member and a professional account
- **When** each of them calls the invitation, consent, client list and client file routes
- **Then** every call is 404 not_found with the same body, no invitation or relation is created and no audit event is written
- **Verification:** Backend: Automated

### PRO-R02 · Invitation by the member
- **Delta:** new
- **Statement:** Only a member MUST be able to start a collaboration by inviting a professional by email with at least one scope among `training`, `nutrition` and `progress`; the invitation MUST be valid for 7 days, be bound to the invited email, be revocable by the member before it is accepted, and be refused for the member's own email, for a professional who already has an active relation with the member and for a second pending invitation to the same email.

#### PRO-002 · The member invites a professional with scopes
- **Delta:** new
- **Requirement:** PRO-R02
- **Type:** Success
- **Priority:** High
- **Given** a member and the flag on
- **When** the member invites `ana.coach@example.com` with the scopes training and progress
- **Then** the response is 201 with status pending, the scopes training and progress, an expires_at 7 days after creation, and the invitation is listed for the member
- **Verification:** Backend: Automated

#### PRO-003 · An invitation with no valid scope or email is rejected
- **Delta:** new
- **Requirement:** PRO-R02
- **Type:** Failure
- **Given** a member
- **When** the member invites with no scope, with the scope `recipes` and with the email `not-an-email`
- **Then** each answer is 422 invalid_invitation with the field in error and no invitation is stored
- **Verification:** Backend: Automated

#### PRO-004 · A second pending invitation to the same email is refused
- **Delta:** new
- **Requirement:** PRO-R02
- **Type:** Failure
- **Given** a member with a pending invitation to `coach@example.com`
- **When** the member invites `Coach@Example.com` again
- **Then** the response is 409 invitation_pending and the first invitation is unchanged
- **Verification:** Backend: Automated

#### PRO-005 · A pending invitation is revoked by the member
- **Delta:** new
- **Requirement:** PRO-R02
- **Type:** Success
- **Given** a member with a pending invitation
- **When** the member revokes it and the professional then tries to accept it
- **Then** the revoke is 200 with status revoked, the acceptance is 410 invitation_unavailable, and an invitation event is audited for each
- **Verification:** Backend: Automated

#### PRO-006 · An invitation is unavailable after 7 days
- **Delta:** new
- **Requirement:** PRO-R02
- **Type:** Failure
- **Priority:** High
- **Given** an invitation created on 2026-01-01 at 10:00
- **When** the professional accepts it on 2026-01-08 at 10:01
- **Then** the response is 410 invitation_unavailable, the status reads expired and no relation is created
- **Verification:** Backend: Automated

### PRO-R03 · Professional account by invitation
- **Delta:** new
- **Statement:** A professional account MUST exist only through an invitation: it is created from a valid invitation link with a name, a password and one specialty among `trainer` and `nutritionist`, with the invited email verified by the link; there MUST be no independent professional registration, a person who is both member and professional MUST use two accounts, and a member account MUST NOT accept an invitation.

#### PRO-007 · A professional account is created from an invitation link
- **Delta:** new
- **Requirement:** PRO-R03
- **Type:** Success
- **Priority:** High
- **Given** a valid invitation for `coach@example.com` with no account behind it
- **When** the invited person sends the link token, a name, a password and the specialty `trainer`
- **Then** the response is 201 with a professional account whose email is verified, specialty trainer, and the relation is still pending until the invitation is accepted
- **Verification:** Backend: Automated

#### PRO-008 · There is no independent professional registration
- **Delta:** new
- **Requirement:** PRO-R03
- **Type:** Failure
- **Priority:** High
- **Given** no invitation
- **When** someone posts a professional signup without a token, with an unknown token and with a revoked token
- **Then** each answer is 404 not_found and no account is created
- **Verification:** Backend: Automated

#### PRO-009 · A member account cannot accept an invitation
- **Delta:** new
- **Requirement:** PRO-R03
- **Type:** Failure
- **Given** a member account and a pending invitation addressed to its own email
- **When** the member account tries to accept
- **Then** the response is 403 not_a_professional and the invitation stays pending
- **Verification:** Backend: Automated

#### PRO-010 · The invitation page handles every state
- **Delta:** new
- **Requirement:** PRO-R03
- **Type:** Success
- **Priority:** High
- **Given** the invitation page for a valid, an expired, a revoked and a different-email invitation
- **When** each is opened
- **Then** the valid one shows the member name, the scopes in plain Spanish and the signup or accept action, the expired and revoked ones show a closed state with no form, and the different-email one asks for the explicit link confirmation
- **Verification:** Web: Automated

### PRO-R04 · Relation, grants and limits
- **Delta:** new
- **Statement:** Accepting an invitation MUST create an `active` relation with one grant per invited scope; the member MUST be able to change the scopes and end the relation, the professional MUST be able to decline an invitation and end the relation, an ended relation MUST NOT be reused and needs a new invitation, and a professional MUST have at most 20 active clients, checked when an invitation is accepted. An invitation accepted by a different email than the invited one MUST be refused unless the accepting professional confirms an explicit account link.

#### PRO-011 · Accepting creates an active relation with the invited grants
- **Delta:** new
- **Requirement:** PRO-R04
- **Type:** Success
- **Priority:** High
- **Given** a pending invitation with the scopes training and progress and a professional signed in with the invited email
- **When** the professional accepts
- **Then** the response is 200 with an active relation holding the grants training and progress, the invitation reads accepted and the member sees the relation
- **Verification:** Backend: Automated

#### PRO-012 · A different email needs an explicit account link
- **Delta:** new
- **Requirement:** PRO-R04
- **Type:** Failure
- **Given** an invitation for `coach@example.com` and a professional account with `other@example.com`
- **When** that professional accepts, first without and then with link_account true
- **Then** the first answer is 409 email_mismatch and creates no relation, the second is 200 with the active relation and the audit event records the explicit link
- **Verification:** Backend: Automated

#### PRO-013 · A professional declines an invitation
- **Delta:** new
- **Requirement:** PRO-R04
- **Type:** Success
- **Given** a pending invitation and the invited professional
- **When** the professional declines it
- **Then** the response is 200 with status declined, no relation exists and the member sees the invitation as declined
- **Verification:** Backend: Automated

#### PRO-014 · The cap of 20 active clients is checked at acceptance
- **Delta:** new
- **Requirement:** PRO-R04
- **Type:** Failure
- **Priority:** High
- **Given** a professional with 20 active clients and a 21st pending invitation
- **When** the professional accepts it, then ends one relation and accepts again
- **Then** the first answer is 409 client_limit and the invitation stays pending, the second is 200 and the professional has 20 active clients
- **Verification:** Backend: Automated

#### PRO-015 · The member changes the scopes of an active relation
- **Delta:** new
- **Requirement:** PRO-R04
- **Type:** Success
- **Priority:** High
- **Given** an active relation with training and progress
- **When** the member sets the scopes to nutrition and progress
- **Then** the response is 200 with the grants nutrition and progress, training is removed and one grant-change event is audited
- **Verification:** Backend: Automated

#### PRO-016 · The member ends the relation
- **Delta:** new
- **Requirement:** PRO-R04
- **Type:** Success
- **Priority:** High
- **Given** an active relation
- **When** the member revokes it
- **Then** the response is 200 with status ended and ended_by member, the professional lists the client as ended and one event is audited
- **Verification:** Backend: Automated

#### PRO-017 · The professional ends the relation
- **Delta:** new
- **Requirement:** PRO-R04
- **Type:** Success
- **Given** an active relation
- **When** the professional ends it
- **Then** the response is 200 with status ended and ended_by professional, and the member sees the relation as ended and one event is audited
- **Verification:** Backend: Automated

### PRO-R05 · Authorization on every request
- **Delta:** new
- **Statement:** Every professional read MUST be authorized on that request against the current relation and grants, never against a claim cached in the session or token; a revoked relation or removed scope MUST deny the next request at once, and a client without an active relation, an ungranted scope or an unknown member MUST answer the same safe not-found or scope denial without revealing which.

#### PRO-018 · A scope that was not granted is denied
- **Delta:** new
- **Requirement:** PRO-R05
- **Type:** Failure
- **Priority:** High
- **Given** an active relation granted training only
- **When** the professional reads the nutrition and the progress of the client
- **Then** each answer is 403 scope_not_granted and no audit read event is written, while training is 200
- **Verification:** Backend: Automated

#### PRO-019 · Revoking denies the next request at once
- **Delta:** new
- **Requirement:** PRO-R05
- **Type:** Failure
- **Priority:** High
- **Given** a professional with an open session who just read a client
- **When** the member revokes the relation and the professional repeats the read with the same session
- **Then** the second read is 404 not_found with no new login and no data
- **Verification:** Backend: Automated

#### PRO-020 · Removing a scope denies that scope at once
- **Delta:** new
- **Requirement:** PRO-R05
- **Type:** Failure
- **Priority:** High
- **Given** an active relation with training and progress and a professional who just read both
- **When** the member removes progress and the professional repeats both reads
- **Then** training is 200 and progress is 403 scope_not_granted
- **Verification:** Backend: Automated

#### PRO-021 · A member who is not a client looks the same as an unknown member
- **Delta:** new
- **Requirement:** PRO-R05
- **Type:** Failure
- **Priority:** High
- **Given** a professional with one client
- **When** the professional reads the file of another member and of a member id that does not exist
- **Then** both answers are the same 404 not_found
- **Verification:** Backend: Automated

#### PRO-022 · Professional routes refuse a member session and no session
- **Delta:** new
- **Requirement:** PRO-R05
- **Type:** Failure
- **Given** a member session and no session
- **When** each calls the professional client list
- **Then** no session is 401 unauthenticated and the member session is 403 not_a_professional
- **Verification:** Backend: Automated

### PRO-R06 · Read-only client data by scope
- **Delta:** new
- **Statement:** A professional MUST read only, and only through the granted scopes: `training` gives strength and cardio sessions, routines and volume; `nutrition` gives days, macros and the active target; `progress` gives the weight and waist trend, records and the training streak; recipes, private notes, the handle, the community profile and the other scopes MUST NOT be returned, and no write route exists for a professional.

#### PRO-023 · The professional lists clients and searches by name
- **Delta:** new
- **Requirement:** PRO-R06
- **Type:** Success
- **Priority:** High
- **Given** a professional with the active clients «Ana Ruiz» and «Luis Gil» and the ended client «Eva Mora»
- **When** the professional lists clients, filters by `ana` and asks for the ended ones
- **Then** the list holds Ana and Luis as active, the filter holds Ana only and the ended filter holds Eva, each row with name, scopes and the relation start and no handle, email or health value
- **Verification:** Backend: Automated

#### PRO-024 · The client summary shows only the granted scopes
- **Delta:** new
- **Requirement:** PRO-R06
- **Type:** Success
- **Priority:** High
- **Given** an active relation granted training and progress with data in all three scopes
- **When** the professional opens the client summary
- **Then** the response lists the scopes training and progress with the last session date, the latest weight and the streak, and has no nutrition key
- **Verification:** Backend: Automated

#### PRO-025 · The training scope returns sessions, routines and volume
- **Delta:** new
- **Requirement:** PRO-R06
- **Type:** Success
- **Priority:** High
- **Given** a client granted training with a strength session, a cardio session and two routines
- **When** the professional reads the training scope
- **Then** the response holds both sessions with their sets and cardio data, the routines and the weekly volume, and one read event is audited
- **Verification:** Backend: Automated

#### PRO-026 · The nutrition and progress scopes return only their data
- **Delta:** new
- **Requirement:** PRO-R06
- **Type:** Success
- **Given** a client granted nutrition and progress with logged days, an active target, weight and waist measures, records and a streak
- **When** the professional reads both scopes
- **Then** nutrition holds the days with calories and macros and the active target and no recipe or food note, and progress holds the weight and waist trend, the records and the streak and no other measure
- **Verification:** Backend: Automated

#### PRO-027 · Nothing outside the scopes is ever returned
- **Delta:** new
- **Requirement:** PRO-R06
- **Type:** Failure
- **Priority:** High
- **Given** a client with recipes, a private note, a handle, a community profile and all three scopes granted
- **When** the professional reads the summary and every scope
- **Then** no response contains a recipe, a note, the handle, the community profile or the client email
- **Verification:** Backend: Automated

### PRO-R07 · Audit visible to the member
- **Delta:** new
- **Statement:** The system MUST record an audit event for every professional read of a client scope, every invitation event (created, accepted, declined, revoked, expired) and every grant or relation change, each with date, professional and scope but never health values; the member MUST be able to list their own events newest first, and a professional MUST NOT be able to read any audit.

#### PRO-028 · A professional read is audited without health values
- **Delta:** new
- **Requirement:** PRO-R07
- **Type:** Success
- **Priority:** High
- **Given** an active relation granted training
- **When** the professional reads the training scope
- **Then** one audit event holds the date, the professional, the scope training and the kind read, and no session or health value
- **Verification:** Backend: Automated

#### PRO-029 · The member lists their audit events
- **Delta:** new
- **Requirement:** PRO-R07
- **Type:** Success
- **Priority:** High
- **Given** a member with an invitation, an accepted relation, a scope change and two professional reads
- **When** the member lists the audit
- **Then** the response holds those events newest first with the professional name and the scope, only the member's own and no health value
- **Verification:** Backend: Automated

### PRO-R08 · Member consent screen
- **Delta:** new
- **Statement:** While the flag is on, Ajustes MUST offer the member a section where they invite a professional by email with scope choices, see pending, accepted, expired and revoked invitations, change the scopes of an active relation, revoke access after a confirmation, and see the audit list; every state MUST have its Spanish copy.

#### PRO-030 · Ajustes offers the invite form and the relations
- **Delta:** new
- **Requirement:** PRO-R08
- **Type:** Success
- **Priority:** High
- **Given** the flag on and a member with a pending, an accepted and an expired invitation
- **When** the member opens the collaboration section of Ajustes
- **Then** it shows the invite form with the three scopes unchecked, the three invitations with their status and expiry in Spanish, and the audit list
- **Verification:** Web: Automated

#### PRO-031 · The member invites from Ajustes
- **Delta:** new
- **Requirement:** PRO-R08
- **Type:** Success
- **Priority:** High
- **Given** the invite form open
- **When** the member enters an email and checks Entreno and Progreso, then sends
- **Then** the form posts those scopes, shows the pending invitation with its expiry and clears the form, and sending with no scope is blocked with an inline message
- **Verification:** Web: Automated

#### PRO-032 · Revoking asks for confirmation and says what happens
- **Delta:** new
- **Requirement:** PRO-R08
- **Type:** Success
- **Priority:** High
- **Given** an active relation in Ajustes
- **When** the member presses revoke and then confirms
- **Then** a confirmation says the professional loses access at once and keeps no copy, and after confirming the relation shows as ended and cancelling changes nothing
- **Verification:** Web: Automated

### PRO-R09 · Professional shell
- **Delta:** new
- **Statement:** A professional MUST use a read-only shell at `/pro` with the tabs Clientes, Invitaciones and Perfil, separate from the member shell; Clientes lists active and ended clients with a search by name and opens a client file whose tabs Resumen, Entreno, Nutrición and Progreso appear only for the granted scopes (Resumen always for an active relation); Invitaciones lists invitations received with accept and decline; Perfil shows the name and the specialty.

#### PRO-033 · The professional shell has three tabs and no member navigation
- **Delta:** new
- **Requirement:** PRO-R09
- **Type:** Success
- **Priority:** High
- **Given** a signed-in professional at 390, 768 and 1280 px
- **When** the professional opens /pro
- **Then** the shell shows Clientes, Invitaciones and Perfil, no Hoy, Entreno, Progreso, Nutrición, Asistente or Comunidad, and a member opening /pro is redirected to the app
- **Verification:** Web: Automated

#### PRO-034 · The clients tab lists, searches and explains empty and full states
- **Delta:** new
- **Requirement:** PRO-R09
- **Type:** Success
- **Priority:** High
- **Given** a professional with clients, then with none, then with 20 active
- **When** the professional opens Clientes and searches by name
- **Then** the list splits active and ended, the search filters by name, the empty state explains that clients arrive through invitations from members, and at 20 the screen says the limit is reached
- **Verification:** Web: Automated

#### PRO-035 · The invitations tab accepts and declines
- **Delta:** new
- **Requirement:** PRO-R09
- **Type:** Success
- **Priority:** High
- **Given** a professional with a pending and an expired invitation
- **When** the professional opens Invitaciones and accepts the pending one
- **Then** the invitation shows the member name and scopes, accepting adds the client to Clientes, the expired one has no actions and a refused acceptance by the cap shows the limit message
- **Verification:** Web: Automated

#### PRO-036 · The client file shows tabs only for granted scopes
- **Delta:** new
- **Requirement:** PRO-R09
- **Type:** Success
- **Priority:** High
- **Given** a client granted nutrition and progress
- **When** the professional opens the client file
- **Then** the tabs are Resumen, Nutrición and Progreso with no Entreno tab, each shows data read-only with no edit control, and a direct visit to the Entreno path shows the access-not-granted state
- **Verification:** Backend: Automated

#### PRO-037 · A revoked client file closes without data
- **Delta:** new
- **Requirement:** PRO-R09
- **Type:** Failure
- **Priority:** High
- **Given** a professional with a client file open
- **When** the member revokes and the professional changes tab
- **Then** the screen shows the access-withdrawn state with a link back to Clientes and no stale data
- **Verification:** Web: Automated

### PRO-R10 · Isolation from Comunidad and the assistant
- **Delta:** new
- **Statement:** Relations, grants and scopes MUST NOT appear in any Comunidad projection, notification, friend list or public page, nor in the assistant tools or answers; a Comunidad block MUST NOT create, end or alter a professional relation and a professional relation MUST NOT alter a block.

#### PRO-038 · A Comunidad block does not touch a professional relation
- **Delta:** new
- **Requirement:** PRO-R10
- **Type:** Success
- **Priority:** High
- **Given** a member with an active relation with a professional account and a Comunidad block between the same two accounts
- **When** the block is created, the professional reads the client and the relation is ended and recreated
- **Then** the relation stays active after the block, the reads succeed, and the block is unchanged by the relation ending
- **Verification:** Backend: Automated

#### PRO-039 · Comunidad never exposes relations or scopes
- **Delta:** new
- **Requirement:** PRO-R10
- **Type:** Success
- **Priority:** High
- **Given** a member with an active relation and friends
- **When** the profile, the preview, the friend list and the notifications are read
- **Then** no response contains a relation, a scope, a professional or an invitation and no notification is created for professional events
- **Verification:** Backend: Automated

#### PRO-040 · The assistant never exposes relations or scopes
- **Delta:** new
- **Requirement:** PRO-R10
- **Type:** Success
- **Priority:** High
- **Given** a member with an active relation and the assistant enabled
- **When** the tools are listed and the member asks who can see their data
- **Then** no tool reads a relation, a grant, an invitation or an audit event and the answer holds none of them
- **Verification:** Backend: Automated

### PRO-R11 · Demo seed
- **Delta:** new
- **Statement:** While the flag is on, the demo seed MUST provide a demo trainer account linked to the demo member with `training` and `progress` grants and one pending invitation, idempotently; with the flag off the seed MUST add none of it. The invitation email MUST be sent through the local mail catcher with the names and a link only, never health data.

#### PRO-041 · The invitation email carries names and a link only
- **Delta:** new
- **Requirement:** PRO-R11
- **Type:** Success
- **Priority:** High
- **Given** a member named «Ana» who invites a professional with training and nutrition
- **When** the invitation is created
- **Then** the local mail catcher holds one email to the invited address that names «Ana» and holds the invitation link and the expiry date, and holds no scope, weight, measure, session or nutrition value
- **Verification:** Backend: Automated

#### PRO-042 · The demo seed links a demo trainer
- **Delta:** new
- **Requirement:** PRO-R11
- **Type:** Success
- **Priority:** High
- **Given** the flag on and the demo seed run twice
- **When** the demo member is read
- **Then** there is one demo trainer with an active relation granted training and progress, exactly one pending invitation, and the second run adds nothing
- **Verification:** Backend: Automated

### PRO-R12 · Environment setting
- **Delta:** new
- **Statement:** The compose project MUST pass `FITOS_PROFESSIONAL_ENABLED` to the backend and the web, with `.env.example` and the infra README documenting it and the flag off by default.

#### PRO-043 · Compose passes the flag
- **Delta:** new
- **Requirement:** PRO-R12
- **Type:** Success
- **Given** the compose project, `.env.example` and the infra README
- **When** the stack starts with and without the variable
- **Then** the backend and the web receive FITOS_PROFESSIONAL_ENABLED, defaulting to false, and `.env.example` and the README document it
- **Verification:** Infra: Manual

### PRO-R13 · Concept and accessibility
- **Delta:** new
- **Statement:** The professional collaboration MUST have an accepted concept at 390 and 1280 px in light and dark, with empty, loading, error and saved states, covering the clients list, the client file with scope tabs, the member invite and consent section in Ajustes and the professional Invitaciones tab; every screen MUST work at 390, 768 and 1280 px, in both themes and at 200% zoom.

#### PRO-044 · The concept files are complete
- **Delta:** new
- **Requirement:** PRO-R13
- **Type:** Success
- **Given** the concept manifest of propose 13a
- **When** the design gates test reads it
- **Then** it lists the four concepts clients list, client file with scope tabs, member invite and consent and professional invitations with viewports 390 and 1280, themes light and dark, the states empty, loading, error and saved, Spanish copy, semantic tokens and no hex colors
- **Verification:** Web: Automated

#### PRO-045 · The professional concepts are accepted
- **Delta:** new
- **Requirement:** PRO-R13
- **Type:** Success
- **Priority:** High
- **Given** the four concepts of the professional collaboration
- **When** they are reviewed against the design gates and DESIGN.md
- **Then** each meets the gates with a calm clinical tone, reuses the canvas, cards and scale, and is listed in DESIGN.md generatedConcepts with an acceptance date before the UI tasks start
- **Verification:** Web: Manual

#### PRO-046 · The professional screens work at every width and theme
- **Delta:** new
- **Requirement:** PRO-R13
- **Type:** Success
- **Priority:** High
- **Given** the member section, the /pro shell and the client file built
- **When** they are used at 390, 768 and 1280 px, in light and dark and at 200% zoom
- **Then** no screen overflows horizontally or loses an action, text stays legible and focus order follows the visual order
- **Verification:** Web: Manual
