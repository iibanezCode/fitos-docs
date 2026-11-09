# User and Access Model

## User Types

### Visitor

An unauthenticated person who can register, sign in, or accept a professional invitation after authentication. A visitor has no access to member data.

A visitor may also view a public profile at `/u/{handle}` when the member has opted in. That view is limited to the allowlisted public fields, is `noindex`, and never exposes health, nutrition, body, import, or professional data.

### Member

The data owner. A member can use training, nutrition, imports, AI features, and export without any professional relationship. AI access and the import allowance depend on the account's plan or an active coach benefit; core logging, Comunidad, export, and deletion never do. A member controls invitations, scopes, and revocation. A member also controls their public profile, social visibility, friendships, and blocks.

### Professional

A trainer or nutritionist with an account and a professional profile. A professional can have many member relationships, but each relationship is independent and scope-limited. A professional needs an active `pro_coach` plan to accept invitations and to create assignments or proposals. A professional never owns member data.

### System

Backend jobs, migrations, and internal services. The system acts on behalf of a member only through explicit, authorized operations and records audit events. There is no privileged "admin" role in the MVP.

## Roles

| Role | Scope of authority | Not allowed |
| --- | --- | --- |
| Member | Own account, profile, training, nutrition, progress, imports within the plan allowance, exports, grants; own public profile, privacy, friendships, blocks | Access another member's data; manage another member's account or social settings; bypass plan entitlements |
| Professional | Own account/profile; read granted scopes of linked members; accept invitations and assign routines or propose targets where granted and the coach plan is active | Edit member logs; invite other professionals; export member data in bulk; access ungranted scopes; act without an active coach plan |
| Social viewer | View allowlisted fields of an opted-in profile, subject to visibility and block rules | Discover members by email; access health data; enumerate private profiles |
| System | Execute migrations, scheduled cleanup, and authorized internal operations | Bypass member authorization; provide an operator UI or bulk member-data access |

A professional's specialty (`trainer` or `nutritionist`) determines which assignment action is available, but both specialties use the same relationship and grant model. A **Social viewer** may be signed in or anonymous; both see the same allowlisted fields. The only operator-facing data path is the moderation email; report triage happens out-of-band, with no operator access to member wellness data.

## Plans and Entitlements

Plans control feature access, never data ownership or portability.

| Plan | Grants | Does not grant |
| --- | --- | --- |
| `member_free` | Hoy, Entreno, Nutrición, Progreso, body measurements, Comunidad, export, account deletion, imports within the free allowance | AI assistant, AI recipe extraction, uncapped imports |
| `member_pro` | Everything in free, the AI assistant, AI recipe extraction, and no monthly import cap | Professional shell |
| `pro_coach` | The professional shell within scopes, invitation acceptance, assignment and proposal actions, up to the active-client cap | Member logs, member export, member data ownership |

Rules:

- The coach benefit grants `member_pro` entitlements to a member with an active
  relationship to a `pro_coach` subscription that is active or in grace.
- Export, deletion, and access to already-recorded data are never gated.
- Comunidad is available on every plan. Plan never changes which fields are visible:
  every viewer sees the same allowlist. It is never an access gate.
- Free imports are capped at 3 batches or 5,000 rows per calendar month, whichever comes
  first; pro has no monthly import cap. The cap message names the limit and reset date and
  confirms that existing data and export remain available: "Has alcanzado el límite
  mensual del plan gratuito: 3 lotes o 5.000 filas. Se renueva el 1 de diciembre. Tus
  datos actuales y la exportación siguen disponibles." The date is computed from the
  allowance window, not hard-coded.
- A free member who opens the assistant sees an explanation of the feature and what pro
  includes, with a link to Ajustes > Plan. There is no waitlist or request form, and the
  rest of the app keeps working.
- A lapsed coach plan keeps client pro access for 14 days (`grace`), then ends the
  benefit. The member keeps data, relationships, and scopes and reverts to
  `member_free`.
- A lapsed coach cannot accept new invitations or create new assignments or proposals;
  existing read grants remain until the member revokes them.
- The active-client cap (20) is checked when an invitation is accepted.
- Entitlements are resolved server-side on every gated operation. A client-provided
  plan value is never trusted.
- The MVP seeds plans and subscriptions. No checkout, payment provider, invoice, or tax
  handling exists in the build. Plan screens show names and entitlements only, labeled
  "Plan de demostración — sin cobro"; no prices are rendered.

## Permissions

### Member capabilities

- Create and manage their account and profile.
- Create, edit, archive, and delete their routines, sessions, meals, recipes, foods, and targets.
- Search Open Food Facts and create custom foods.
- Run imports, review mappings, confirm batches, and revert batches.
- Run AI recipe extraction and ask the assistant about their own data when the account
  has pro entitlements; otherwise see the upgrade state.
- Import data on every plan, within the free allowance; pro has no monthly cap.
- Invite professionals, select scopes, change scopes, and revoke access.
- View the audit trail for their data.
- Export their data and delete their account.
- Create and maintain an opt-in public profile with handle, display name, bio, and a
  generated initials avatar.
- Set per-field visibility for profile, training streak, and weekly summary.
- Send, accept, decline, cancel, and remove mutual friendships.
- Block and report another member, and remove a friend.
- Preview exactly what others see before enabling sharing.

### Social capabilities and privacy matrix

Social sharing is opt-in and private by default. The only shareable values are:

- Handle, display name, a generated initials avatar, and optional short bio.
- Training streak and this week's completed session count (weekly consistency).

Never shareable through the social surface:

- Calories, macros, meals, recipes, or nutrition targets.
- Weight, waist, or any body measurement.
- Imported files, provenance payloads, or raw health records.
- Professional relationships, scopes, assignments, or proposals.
- Private notes or AI conversations.

| Viewer | Private profile | Friends profile | Public profile |
| --- | --- | --- | --- |
| Member (owner) | Full own profile | Full own profile | Full own profile |
| Accepted friend | Minimal private page | Allowlisted fields | Allowlisted fields |
| Signed-in non-friend | Minimal private page | Minimal private page | Allowlisted fields |
| Anonymous visitor | Minimal private page | Minimal private page | Allowlisted fields |
| Blocked member | Nothing | Nothing | Nothing |

Rules:

- A friendship exists only after both members accept. There are no followers.
- Discovery is by exact handle or invite link only. No email search, contact upload, or directory.
- Blocking removes the friendship, hides both profiles in both directions, and prevents new requests. It applies immediately.
- A visibility downgrade or block invalidates any cached projection immediately.
- The member can change or revoke visibility at any time without deleting the account.
- No direct messaging, comments, or feed. Reports create an auditable moderation item
  and notify the operator by email.
- Plan tier never changes visibility. The same allowlist applies to signed-in and anonymous viewers.
- Public profiles are `noindex`, excluded from sitemaps, and expose no health data even when public.

### Professional capabilities by scope

| Capability | `training` | `nutrition` | `progress` |
| --- | --- | --- | --- |
| View training sessions, routines, and volume | Yes | No | Read-only summary if granted |
| View meals, recipes, and macro totals | No | Yes | Read-only summary if granted |
| View body measurements and progress trends | No | No | Yes |
| Assign a routine snapshot | Yes | No | No |
| Propose a nutrition target | No | Yes | No |
| Edit member-created records | No | No | No |
| Export member data in bulk | No | No | No |
| Invite or revoke other professionals | No | No | No |

Scope rules:

- `progress` is a read-only summary scope. It does not grant access to raw training or nutrition records unless those scopes are also granted.
- Assignment requires the relevant write capability inside the scope; read access alone is not enough.
- A professional may only act on members with an `active` relationship and an active grant.
- Full meal-plan assignment is out of MVP scope; it is a later evolution. Nutritionists assign daily targets only.
- The member may accept, override, or reject a proposed nutrition target, and may archive
  an assigned routine. The override copy explains that the professional sees the final
  target, not intermediate changes: "Has ajustado el objetivo propuesto. Tu profesional
  verá el objetivo final, no los cambios intermedios."
- Assignment and target proposals may carry a short one-way note. There is no reply
  thread, chat, or comment system in the MVP.
- A professional sees only active relationships in the client list; finalized
  relationships expose the member name and end date but no health data.

### Invitation capabilities

- Only a member can invite a professional.
- Only the invited email or an explicitly linked verified account can accept.
- A professional can accept or decline an invitation; they cannot invite a member.
- A member can revoke an invitation before acceptance.

## Ownership Boundaries

| Artefact | Owner | Professional access |
| --- | --- | --- |
| Account and profile | The person | None |
| Training sessions and sets | Member | Read within `training`; no edit |
| Nutrition logs and meal snapshots | Member | Read within `nutrition`; no edit |
| Progress and body measurements | Member | Read within `progress`; no edit |
| Routines created by the member | Member | Read within `training` |
| Routine templates created by a professional | Professional | Can use for assignment |
| Assigned routine snapshot | Member | Read within `training`; can supersede, not rewrite |
| Nutrition target | Member | Can propose within `nutrition`; member accepts/overrides |
| Imports and provenance | Member | No access by default |
| Audit events | Member-visible | No access by default |
| Public profile and privacy settings | Member | No access |
| Friendships, friend requests, and blocks | Shared between the two members; each controls their side | No access |
| Streak projection | Member; computed from member data | No access |
| Professional profile | Professional | Self-managed |

Ownership rules:

- A professional relationship never transfers ownership of member data.
- An assigned routine becomes a member-owned snapshot. Revocation stops future assignments but does not delete the snapshot or historical sessions.
- A nutritionist-proposed target is a suggestion. The active target is member-owned and can be overridden.
- A professional cannot delete, export, or bulk-download member data in the MVP.

## Access Rules

1. **Deny by default.** Every backend endpoint starts from no access and requires an authenticated actor plus an explicit rule.
2. **Resource-level authorization.** The backend verifies that the resource belongs to the member or that an active grant covers the requested scope.
3. **No JWT-only authorization.** A valid token is not enough. Relationship status and grants are checked on each request, so revocation is immediate.
4. **No client-side enforcement.** UI hiding is usability only; the API is the security boundary.
5. **Scope-limited queries.** Professional queries filter by member id and granted scope; the backend never returns a full member record and relies on the UI to hide fields.
6. **File access.** Uploaded files are private. Access requires an authorized, short-lived URL or an authenticated streaming endpoint.
7. **Assistant tools.** Every assistant tool call carries the member identity and applies the same authorization rules as the equivalent API endpoint. The model cannot choose arbitrary SQL or bypass scopes.
8. **Export.** Only the member can export their data. A professional cannot trigger an export for a member in the MVP.
9. **Audit.** Professional reads, assignments, grant changes, imports, reverts, exports, and deletions produce audit events.
10. **Invitation binding.** An invitation is bound to the invited email. Accepting with a different verified email requires an explicit account-linking step; otherwise it is rejected.
11. **One active relationship per pair.** A member and a professional have at most one active relationship. Re-inviting after revocation creates a new relationship with new grants; old grants are never restored automatically.
12. **Multiple relationships allowed.** A member may have several professionals with different scopes; each relationship is isolated. A professional cannot see another professional's relationship, grants, or activity.
13. **Private by default.** Every social field starts private. Sharing requires an explicit member action, and every downgrade applies immediately.
14. **Allowlist only.** Social responses are built from a fixed field allowlist on the server. No serializer may take a member record and strip fields.
15. **Friendship and block re-checked per request.** A valid session or cached page does not grant social access. Friendship status, visibility, and block status are read from the database on each request.
16. **No social path to health data.** A social endpoint must never return training sessions, nutrition logs, body measurements, imports, professional data, or AI content. The shared streak and consistency are computed server-side.
17. **No enumeration.** Profile lookup is by exact handle only. List, search, and bulk endpoints are not exposed publicly. Rate limiting and `noindex` apply to public profiles.
18. **Professional and social separation.** A professional relationship never reveals social data, and a friendship never reveals professional scope or assignments.
19. **Export coverage.** The member export includes their own profile, friendships, friend requests, blocks, reports they filed, and assistant conversations as text plus the supervised action state. It excludes reports about the member, operator notes, provider ids, token counts, and cost metadata.

## Revocation / Expiry

### Grant revocation

- The member can revoke one scope without ending the relationship.
- Revocation is effective on the next request.
- The professional's UI shows the scope as unavailable and removes dependent actions.
- Audit records the actor, scope, timestamp, and reason (optional).

### Relationship revocation

- The member or the professional can end the relationship.
- All grants become `revoked` immediately.
- The professional loses access to all member data, including `progress`.
- The member's data, assigned routine snapshots, and targets remain intact.
- The professional's own profile and other member relationships are unaffected.

### Social visibility revocation

- Downgrading visibility or removing a friend takes effect on the next request.
- Blocking removes the friendship, hides both profiles, and cancels pending requests between the pair.
- The other member is not notified of a block and cannot see whether the profile still exists.
- Cached profile responses are invalidated; no stale public copy may survive a visibility change.
- Reports remain in the moderation audit even if the profile is later made private.

### Trust and safety

- A report records the reporter, the reported member, a reason, an optional note, a
  timestamp, the reported handle, and a snapshot of the public profile fields visible at
  report time.
- Report states are `open`, `actioned`, and `dismissed`. Only the operator changes them.
  The reporter receives a generic confirmation and is never told the outcome or any
  action taken.
- Reports are retained for 12 months, then purged. A report never changes a profile's
  visibility automatically; only the member or the operator can do that.
- If either account is deleted, the report is anonymized as described under account
  deletion; it never keeps an identifier of the deleted member.
- The operator is notified by email with the report details. There is no admin console or
  admin role in the MVP; triage happens out-of-band.
- Public profile and handle resolution: 60 requests per minute per IP. Friend requests: 10
  per member per day and 3 per target per month. Reports: 5 per member per day, with at
  most one open report per reporter-target pair. Blocks are not rate-limited.
- Rate limits return a plain error without revealing whether the target profile exists.
- The public-profile feature sits behind a config flag, off by default, and is turned on
  only after blocking, reporting, the privacy matrix, the preview, `noindex`, deletion and
  export coverage, and rate limiting all work. Even then, each member opts in and starts
  private.
- Avatars are generated initials on a deterministic token color. There is no photo
  upload, image processing, or image moderation in the MVP.

### Assistant conversation expiry

- Conversations are kept for 90 days after the last message, then hard-deleted with
  their message content.
- Only an audit event that the conversation expired remains; it carries no message text.
- The member can delete a conversation at any time, and account deletion removes all of
  them.
- Expired or deleted conversations cannot be restored.

### Invitation expiry

- Invitations expire after 7 days by default.
- An expired invitation must be reissued; it cannot be silently reactivated.
- An invitation can be revoked before acceptance.

### Account deletion

- Deleting a member account revokes all active relationships first.
- Member-owned data and private files are deleted, including the public profile, privacy settings, friend requests, friendships, and blocks.
- Assistant conversations are deleted immediately, including their message content.
- Moderation reports involving the member are anonymized: the record keeps the report id, category, timestamps, and outcome, and drops member identifiers, the reported handle, the profile snapshot, and any free-text note.
- Audit events replace the member id with a random per-account pseudonym, keep event type
  and timestamps for 12 months, and drop free-text details; the pseudonym cannot be
  resolved back to the person.
- Deleting a professional account revokes their relationships; member data remains.

### Session and token handling

- Access tokens live 15 minutes; refresh tokens live 30 days and rotate. The absolute
  session limit is 30 days.
- Login is limited to 5 attempts per minute per IP and email, with a progressive delay.
- Revocation is enforced by database state, not by waiting for token expiry.
- A revoked professional with a valid token still fails authorization.
- Password reset, email change, and account deletion revoke existing sessions.
- Google account linking requires a verified Google email that matches a verified existing
  email. Otherwise the member signs in first and links from Ajustes > Seguridad; no silent
  linking by email alone.

## Edge Cases

- **Dual-role account:** a professional who also wants to track personal wellness data uses a separate member account in the MVP. Combining member and professional profiles in one account is out of scope.
- **Google email already registered with a password:** sign in with the password first, then link Google from Seguridad. Never merge accounts purely on a matching email.
- **Google account with an unverified email:** refuse linking and explain how to verify it.

- **Invitation to an unregistered email:** store the invitation pending; allow acceptance after registration with the same verified email.
- **Invitation accepted by the wrong account:** reject; require the invited person to verify the email or explicitly link the account.
- **Duplicate invitation:** reuse the pending invitation instead of creating duplicates; resending refreshes delivery but not scope.
- **Member changes email after inviting:** the existing invitation remains bound to the original email until reissued or revoked.
- **Professional changes email:** re-verify the account; existing relationships remain unless security policy requires re-confirmation.
- **Revocation during a professional request:** the in-flight request may complete if authorization was already checked; the next request fails. Sensitive writes should re-check authorization at commit time.
- **Grant added while the professional is signed in:** the next request sees the new scope; no re-login required.
- **Grant removed while the professional has a cached page:** the UI must refetch and show access revoked; stale cached data must not be trusted for new actions.
- **Member deletes a routine assigned by a professional:** the member's copy is deleted; the professional's template remains; audit records the deletion.
- **Professional deletes their template after assignment:** the member's snapshot remains usable.
- **Member revokes `training` but keeps `progress`:** the professional sees only progress summaries, not sessions or routines.
- **Professional with both specialties:** the profile may declare both, but assignment actions still require the relevant scope; the relationship remains one record.
- **Cross-member IDOR:** return 404 or 403 without leaking resource existence; audit the attempt.
- **Assistant asks for another member's data:** deny; the assistant cannot change the member identity.
- **Audit log access:** only the member can view their audit trail; professionals see only their own actions if a future feature exposes it.
- **Export after revocation:** the member can still export; the professional cannot.
- **Deleted professional account with pending invitation:** invitation expires; no access is granted.
- **Time-bound access:** not in the MVP. If added later, expiry must be enforced by the same grant check, not only by UI.
- **Professional and social separation:** a professional sees only the professional scopes they were granted, even if the member has a public profile. The public view and the professional view never merge.
- **Handle collision or rename:** handles are unique and case-insensitive. A change is allowed at most once per 30 days; the old handle is retired, never recycled, and old links resolve to a minimal "perfil no disponible" page instead of another member.
- **Duplicate friend request:** a pending request is reused; accepting twice is idempotent; a request from a blocked member is dropped without revealing block status.
- **Friendship with a deleted account:** the friendship and pending requests are removed when either account is deleted.
- **Visibility change during a page view:** the fetched response may reflect the previous state, but the next request reflects the change; the UI must not offer actions based on stale visibility.
- **Blocked member tries a public profile:** return the minimal private page, not a 403 that confirms the block.
- **Shared streak after a revoked or deleted session:** recompute immediately from the remaining sessions; a streak may shrink or reset, and the UI and shared projection must not cache the old value.
- **Free member reaches the import cap:** block confirmation before persistence with
  the exact remaining allowance and reset date; existing batches, data, and export stay
  untouched.
- **Import cap boundary:** a batch whose accepted rows would exceed either 3 batches or
  5,000 rows is rejected atomically at confirmation. The allowance is consumed only by a
  confirmed batch, so an abandoned preview consumes nothing.
- **Coach plan past due:** the coach enters `grace`; clients keep pro for 14 days. A
  client who was already free is unaffected. The professional sees the grace banner in
  Perfil and a compact banner in Clientes; the member sees "Pro por tu coach" in Ajustes
  > Plan without a countdown.
- **Coach plan lapses:** the coach cannot accept new invitations or create new
  assignments or proposals; existing relationships, grants, and member data remain.
- **Coach at the client cap:** inviting is allowed but accepting a new client beyond the
  cap is rejected with a clear explanation; existing clients are unaffected.
- **Assigned client loses pro after the coach grace ends:** the client drops to
  `member_pro`-denied features only; routine, provenance, audit, and export remain
  available.
- **Plan changes mid-session:** the next server request uses the new entitlement; cached
  UI must re-evaluate before showing pro-only actions.
- **Member sets profile public while a report is open:** the profile stays visible unless moderation or the member changes it; the report remains auditable.
- **Assistant conversation reaches 90 days while open:** the next request returns an
  expired state, offers a new conversation, and never shows partial history.
- **Free member reaches the import cap:** the message names the limit and reset date,
  states that existing data and export remain available, and offers no checkout.
- **Demo plan screen:** plan names and entitlements appear with "Plan de demostración —
  sin cobro"; no price, billing date, or checkout control is rendered.
- **Report filed against a profile that then turns private:** the report stays `open` with
  its snapshot until the operator closes it; the profile's current visibility is never
  copied into another member's view.
- **Member reports the same person again:** reused only while a report between the pair is
  `open`; otherwise a new report consumes the daily allowance.
- **Report on a deleted account:** the report is anonymized and cannot be linked back to
  the deleted member.
- **Public profiles disabled by config:** the public route returns the minimal private
  page, and only seeded demo accounts can be enabled for evaluation.
- **Rate limit hit on a handle lookup:** return a generic throttling response without
  confirming whether the handle exists.
- **Avatar rendering:** initials are derived from the display name and colored from a
  deterministic token; no upload path exists, so there is nothing to moderate.
