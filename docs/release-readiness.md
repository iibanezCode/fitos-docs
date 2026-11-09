# Release Readiness

Status: pre-release checklist. Nothing here blocks the local MVP, the repository harness,
or the first vertical slice. It becomes required before real member data, a public
deployment, real payments, or commercial distribution.

## How to use this document

- **Local MVP:** synthetic data, Docker Compose, no public traffic, no real users.
- **Pre-release:** any real member data, public URL, production OAuth, production email,
  or Open Food Facts distribution.
- Check a box only with evidence. Link the test, configuration, or runbook inline.
- Legal and independent security review cannot be self-certified. Use this document to
  prepare the review, not to replace it.

## 1. GDPR and privacy

### 1.1 Data inventory

| Data | Purpose | Classification | Store | Retention | Member controls |
| --- | --- | --- | --- | --- | --- |
| Account and auth | Sign-in, sessions, security | Personal; password hash and OAuth subject are sensitive | PostgreSQL; HttpOnly cookies | Until deletion, then backup rotation | Export, delete, revoke sessions |
| Profile | Identity and display | Personal | PostgreSQL | Until deletion | Edit, export, delete |
| Training | Routines, sessions, sets, notes | Health-related | PostgreSQL | Until deletion | Edit, export, delete |
| Nutrition | Meals, foods, recipes, targets, quick entries | Health-related | PostgreSQL | Until deletion | Edit, export, delete |
| Body measurements | Weight and waist trends | Health | PostgreSQL | Until deletion | Add, edit, delete, export |
| Imports | Source files, payloads, provenance | Health-related | MinIO and PostgreSQL | Source 90 days; payload with the imported record | Revert, delete, export |
| Social | Public profile, privacy settings, friendships, requests, blocks | Personal | PostgreSQL | Until deletion or relationship end | Visibility, export, delete |
| Reports | Reporter, target, reason, note, profile snapshot, state | Personal; free text | PostgreSQL | 12 months; snapshot purged; anonymized on deletion | File a report; export filed reports |
| Professional | Relationships, grants, notes, assignments, proposals | Personal and health-related | PostgreSQL | Until relationship end; member data remains | Grant, revoke, override, archive |
| Assistant | Conversations and supervised proposals | Personal and health-related | PostgreSQL | 90 days after the last message; immediate on deletion | Delete, export |
| Audit | Security-relevant events | Pseudonymous security data | PostgreSQL | 12 months | Read-only |
| Logs | Request metadata and AI usage | Pseudonymous operational data | Local logs | To be fixed before release | None directly; subject to DSAR |
| Backups | Encrypted database and MinIO archive | Mirrors the data above | Local encrypted files | To be fixed before release | Through restore and deletion process |

Training, nutrition, weight, and waist data may qualify as health data under GDPR
Article 9. Legal review must confirm the applicable condition and consent model.

### 1.2 Legal basis to confirm

| Processing | Candidate basis | Notes |
| --- | --- | --- |
| Account, core logging, export, deletion | Contract | Required to provide the service |
| Security, audit, abuse prevention | Legitimate interest | Requires a balancing test and a retention limit |
| Optional social profile and per-field sharing | Consent | Per-field opt-in; withdrawing consent hides the field |
| AI assistant and recipe extraction | Contract for pro, or explicit consent | Confirm with counsel; the provider must not train on member data |
| Health-related training, nutrition, and measurements | Explicit consent or another Article 9 condition | Legal review required |
| Professional collaboration | Contract plus the member's scoped grant | Confirm controller/processor roles with counsel |
| Transactional email | Contract or legitimate interest | No marketing or social digest in the MVP |

### 1.3 Retention and deletion

- Member deletion removes member-owned rows and objects, assistant conversations, and
  private files, and anonymizes moderation reports and audit events as documented.
- Assistant conversations expire 90 days after the last message.
- Import source files expire after 90 days or on batch/member deletion.
- Reports are purged after 12 months; the public-profile snapshot is purged on the same
  schedule.
- Audit events keep the event type and timestamps for 12 months under a random
  per-account pseudonym.
- Log and backup retention must be fixed before release; backups must rotate out deleted
  data within the documented window.
- A legal hold process must be defined with counsel before real users.

### 1.4 Data subject rights

- [ ] Access and portability: CSV/JSON export covers the member's own profile, training,
  nutrition, measurements, imports, social graph, filed reports, and assistant text plus
  action state.
- [ ] Rectification: profile and record editing paths are available.
- [ ] Erasure: account deletion, with the documented report and audit exceptions.
- [ ] Restriction and objection: a published operator contact and a documented runbook.
- [ ] Consent withdrawal: social visibility can be turned off; AI remains optional.
- [ ] Request identity verification and a response target of one month, confirmed with
  counsel.
- [ ] No automated decision-making with legal or similarly significant effects.
- [ ] Minimum age and any age-assurance requirement are decided before public sign-up.
- [ ] Cookie notice covers only essential cookies; add consent if analytics or marketing
  is introduced.

### 1.5 Processors and transfers

| Provider | Role | Data | Location | Agreement | Notes |
| --- | --- | --- | --- | --- | --- |
| Local hosting | None in the MVP | None | Local machine | Not applicable | Production hosting is out of scope |
| Mailpit | Local email capture | Verification and reset messages | Local machine | Not applicable | Replace with a production provider before release |
| DevExpert Inference | AI processor | Prompts, recipe documents, assistant questions | To confirm | DPA and retention terms to confirm | Confirm no training on member data |
| Open Food Facts | Public data source | Food and barcode queries; no member identity | Public service | ODbL attribution | Review distribution terms before release |
| MinIO | Local object storage | Private imports and recipe sources | Local machine | Not applicable | Production storage is out of scope |

- [ ] Maintain a processor and subprocessor inventory.
- [ ] Sign a DPA with every production processor.
- [ ] Confirm the transfer mechanism if a processor is outside the EEA.
- [ ] Confirm AI provider retention, training, and deletion terms.
- [ ] Document the breach notification process and the 72-hour trigger.
- [ ] Keep Article 30 records of processing.
- [ ] Complete a DPIA screening for health data, social sharing, and AI processing.
- [ ] Publish the privacy policy and consent copy.
- [ ] Record consent for optional social sharing and any AI processing that relies on it.
- [ ] Implement and test the retention jobs.
- [ ] Write and rehearse the data-subject-request runbook.

### 1.6 Open legal questions

- The Article 9 condition for health-related training, nutrition, and measurement data.
- Controller and processor roles between the operator, the member, and the professional.
- AI provider location, retention, subprocessors, and training terms.
- Production email provider and its DPA.
- Backup and log retention windows.
- Minimum age and age assurance.
- Open Food Facts distribution and derived-database obligations.
- Privacy-policy and consent wording in Spanish.

## 2. Security checklist

### 2.1 Authentication and sessions

- [ ] Argon2id with per-user salts; parameters benchmarked on the deployment machine.
- [ ] Password minimum is 12 characters with no forced composition rules.
- [ ] Email verification and password reset use single-use, hashed tokens with short TTLs.
- [ ] Access tokens live 15 minutes; refresh tokens live 30 days and rotate; the absolute
  session limit is 30 days.
- [ ] Cookies are `HttpOnly`, `Secure` where HTTPS, and `SameSite=Lax`.
- [ ] CSRF uses origin checks plus a double-submit token for state-changing requests.
- [ ] Login is limited to 5 attempts per minute per IP and email; errors are generic.
- [ ] Google OAuth uses state and PKCE; linking requires a verified matching email.
- [ ] Password reset, email change, and account deletion revoke existing sessions.
- [ ] Secrets live only in the environment; none appear in git, logs, errors, or fixtures.

### 2.2 Authorization

- [ ] Every read and write resolves the actor, relationship, and scope on the server.
- [ ] The authorization matrix covers every role, scope, and resource, including IDOR
  attempts.
- [ ] Plan entitlements are resolved server-side; client state is never trusted.
- [ ] Grant and relationship revocation takes effect on the next request, regardless of
  token validity.
- [ ] Professional access is read-only within granted scopes; there is no bulk member
  export.
- [ ] Ungranted professional tabs do not exist in the DOM.
- [ ] Export and deletion are owner-only and never gated by plan.
- [ ] Assistant tools use the same authorization layer as the app.
- [ ] Public profiles re-check visibility and block status on every request.
- [ ] There is no admin role, operator UI, or bulk member-data path.

### 2.3 Data and files

- [ ] TLS is used for any non-local deployment; local camera demos use a trusted
  certificate.
- [ ] Object storage is private; there are no public URLs.
- [ ] Presigned GET URLs are short-lived, for example 5 minutes.
- [ ] Uploads are validated by MIME type, extension, size, and content sniff.
- [ ] Import limits enforce 25 MB, 50,000 rows, and a 5-minute processing ceiling.
- [ ] Object keys are namespaced and never use user-supplied filenames.
- [ ] CSV formula injection and malformed-input cases are covered by negative tests.
- [ ] Backups are encrypted with age and a restore has been verified.
- [ ] Logs are pseudonymous, exclude raw health data, and redact secrets.
- [ ] Disk encryption on the demo machine is documented.
- [ ] Dependencies and container images are pinned and scanned.
- [ ] Containers run as non-root where practical.
- [ ] A secret scan runs in CI.

### 2.4 AI

- [ ] The provider key stays server-side; no `NEXT_PUBLIC_*` AI variable exists.
- [ ] Every call has an explicit timeout and no automatic retries.
- [ ] Structured output is schema-validated, length-capped, and stripped of unknown
  action types.
- [ ] AI never writes without member confirmation; only the three allowlisted proposals
  exist.
- [ ] Document text is treated as untrusted and cannot invoke write tools.
- [ ] Only the data needed for the task is sent; no unrelated health history or identity
  is included.
- [ ] Prompt injection, malformed output, quota exhaustion, and provider outage are tested.
- [ ] Token, latency, and cost logging is enabled with per-operation limits.
- [ ] Provider retention, training, and subprocessor terms are confirmed before release.

### 2.5 Social and moderation

- [ ] Profiles are private by default with per-field opt-in and a preview.
- [ ] The server enforces the allowlist; no calories, macros, meals, weight, waist,
  measurements, imports, professional data, or assistant content are exposed.
- [ ] Public profiles are `noindex` and excluded from sitemaps.
- [ ] Blocking takes effect in both directions immediately and invalidates cached
  projections.
- [ ] Reports email the operator, keep `open`/`actioned`/`dismissed` states, retain the
  snapshot for 12 months, and anonymize on deletion.
- [ ] Rate limits are enforced: 60 profile/handle requests per minute per IP, 10 friend
  requests per member per day, 3 per target per month, 5 reports per member per day, and
  one open report per reporter-target pair.
- [ ] The public-profile config flag is off by default and enabled only after the full
  trust-and-safety gate passes.
- [ ] Errors and timing do not reveal whether a private profile exists.
- [ ] Avatars are generated initials only; there is no photo upload.

### 2.6 Operations and verification

- [ ] Audit events cover access, imports, reverts, exports, grants, visibility changes,
  blocks, reports, and deletion.
- [ ] A backup restore drill has been completed and documented.
- [ ] An incident-response runbook and owner exist.
- [ ] A vulnerability-disclosure contact exists.
- [ ] Log review and alerting are defined, even for the local demo.
- [ ] A threat model has been reviewed against the authorization, file, AI, and social
  surfaces.
- [ ] An independent security review is completed before a public release.

## 3. Pre-release gates

| Gate | Trigger | Evidence |
| --- | --- | --- |
| Legal and privacy review | Before any real member data | Signed review and updated privacy copy |
| Processor and DPA review | Before production email, AI, or hosting | DPA inventory and signed agreements |
| Privacy policy and consent copy | Before public sign-up | Published policy and consent records |
| Google OAuth production setup | Before public Google login | Consent-screen, privacy-policy, and verification evidence |
| Open Food Facts distribution review | Before commercial or public distribution | Terms review and attribution evidence |
| Public-profile flag | Before enabling the feature | Trust-and-safety gate checklist |
| Independent security review | Before public release | Review report and remediation log |
| Backup restore drill | Before the demo or release | Restore log with verified data |
| DSAR and incident runbooks | Before real users | Rehearsed runbooks and owner |
| Concept images | No gate | Accepted limitation; written design guidance is authoritative |

## 4. Status

- Local MVP: not blocked.
- Real-user release: blocked until the legal and security gates above are checked.
- Owner: solo developer. External reviewers: legal counsel and an independent security
  reviewer, engaged before release.
