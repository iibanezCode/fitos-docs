# Decisions: 14 Comunidad

## Plan agreed with the product owner

Release after v0.7.1. One propose and one deliver, REF `14-community`, new spec module COM (Comunidad). The only existing module modified is NAV, and only NAV-R01 (the shell and top bar). ACC, AUT, TRP and the Hoy requirement NAV-R03 are not modified. Rows marked "Drafting default" were fixed by the drafter under the rule of choosing the most conservative option, and are to be confirmed at freeze.

| # | Decision | Reason |
| --- | --- | --- |
| D01 | Full scope: mutual friends with requests, a profile with per-field visibility, blocks, reports, and in-app notifications with a bell and one unread count. | Product owner's choice. |
| D02 | Visibility values are `private`, `friends` and `public`, per field, and every field is `private` by default. | Product owner's choice; `proposes.md` 14. |
| D03 | The public profile at `/u/[handle]` is `noindex` and sits behind the configuration flag `FITOS_PUBLIC_PROFILE_ENABLED`, off by default, until the legal checklist in `release-readiness.md` is met. | Product owner's choice. |
| D04 | The allowlist is handle, display name, generated initials avatar, bio, training streak (`current_weeks` of `GET /progress/training`) and this week's completed sessions. It is applied on the server. Never health, nutrition or measurement data. | Product owner's choice; the streak already exists in TRP. |
| D05 | Friends are mutual only. There are no followers, ranking, feed, comments or messaging. A friend is added only by exact handle: a request that the other person accepts or declines. No partial search and no directory. | Product owner's choice. |
| D06 | Handle rules: lowercase, 3 to 30 characters, a letter first, reserved names, changeable once every 30 days. | Product owner's choice; characters (letters, digits, `_`, `-`) from `member-global-surfaces.md`. |
| D07 | A block applies at once in both directions. | Product owner's choice. |
| D08 | Reports are rate-limited, audited and sent by email to the operator. There is no administration console and no admin role. | Product owner's choice. |
| D09 | Account deletion does not exist in the product yet. This propose provides and tests `purge_member_community(member_id)` (profile, requests, friendships, blocks made and received, notifications deleted; reports anonymized) and declares the requirement; propose 15 MUST call it when it builds deletion. No deletion route or screen is added here. | Product owner's instruction to decide and note it; the cascade is covered by what exists. |
| D10 | Entry: a «Comunidad» button in the top bar beside Asistente, a global surface outside the tabs, one entry per screen size. The bell with the unread count sits in the same bar. Hoy gets no social card and NAV-R03 is not touched. | Product owner's choice. |
| D11 | Only NAV-R01 is modified, to add the top bar entries. NAV-R01 and the other four NAV requirements already carry `Evidence`, so no evidence is missing before freeze. The design-gate case for Comunidad lives in COM, not in NAV-R04. | Keeps the touch on NAV to one requirement and avoids the requirements other proposes modify (NAV-R03, RTN, SES, NUT). |
| D12 | All routes are in a new shared contract `community-api`. Existing contracts are unchanged. | Keeps the propose 01 and 08 contracts intact. |
| D13 | Test links follow D15 of 10bc: backend `classname` `tests.test_com` and `name` `test_<title in snake case>`; web `classname` `tests/com.test.tsx` (`tests/nav.test.ts` for the NAV cases) and `name` the title in snake case. Plans MUST create tests with exactly these names. | Lesson from v0.1.0. |
| D14 | Five cases are shared-contract points with a producer and a consumer test: COM-NEW-profile-saved, COM-NEW-request-sent, COM-NEW-notification-on-request, COM-NEW-public-profile-friend-view and COM-NEW-report-filed. Cases that name both Backend and Web Automated have one point for each platform. | Same pattern as 08ab. |
| D15 | `depends_on` only links tasks of the same repo. The order across repos is the order of the sprints and of the task list: 14a (BE T01, WEB T01 concept, BE T02, BE T03), 14b (BE T04, WEB T02, WEB T03), 14c (BE T05, BE T06, INFRA T01, WEB T04). One task at a time. | Harness rule; tasks run one at a time per propose. |
| D16 | Design gate: one concept task first in the web chain (`docs/design/concepts/14/` in fitos-web) covering the screens listed in `proposes.md` 14; the product owner accepts it (manual case COM-NEW-comunidad-concepts-are-accepted) before the web UI tasks start. | `proposes.md` 14 Design, NAV-R04. |

## Drafting defaults to confirm at freeze

| # | Default | Reason |
| --- | --- | --- |
| D17 | Four visibility keys: `display_name`, `bio`, `streak`, `weekly_sessions`. The handle is identity, not a field, and the initials avatar follows the display name. The display name itself is edited in Ajustes (ACC), not in Comunidad. | `user-and-access-model.md` lists per-field visibility; the exact fields were left open. |
| D18 | A viewer who can see no field, an unknown handle, a released handle and a blocked member all get the same `404 not_found`. This resolves the «minimal private page» of the access matrix in favor of «errors and timing do not reveal whether a private profile exists». | `release-readiness.md` 2.5; the safest reading. |
| D19 | While the flag is off, `public` cannot be saved (`422 public_profile_disabled`), a stored `public` behaves as `friends`, and anonymous visitors and non-friends get `404`. The web shows the option disabled with an explanation. | A gated feature must explain itself and never expose more than agreed. |
| D20 | The handle is stored lowercased; the input may be in any case. The first handle can be set at any time; a later change locks the next one for 30 days counted from the last change. A released handle is free immediately; no cool-off. | Reading of «changeable at most once per 30 days»; the cool-off adds scope. |
| D21 | Numbers from `release-readiness.md` 2.5: 60 profile, handle and request calls per minute per IP, 10 requests per member per 24 hours, 3 per target per 30 days, 5 reports per member per 24 hours and one open report per reporter and reported. Rolling windows. | The checklist fixes them. |
| D22 | A member has at most 100 friends (`409 friend_limit`). | Bounds the friend list and its streak lookups; not in the sources. |
| D23 | Sending a request to an unknown handle answers `404`, which reveals that a handle exists to a signed-in member who can send 10 requests a day. The alternative (a silent generic `201`) is heavier and misleading. A blocked sender also gets `404`; a blocker gets `409 blocked`. | Inherent to adding by exact handle; to be confirmed. |
| D24 | A request counterpart shows only the handle until the friendship exists. Declining, cancelling and removing a friend notify nobody. | Conservative disclosure. |
| D25 | Bio at most 160 characters; report note at most 500; report reasons `harassment`, `impersonation`, `inappropriate_content`, `spam`, `other`. | Not fixed in the sources. |
| D26 | The invite link mentioned in `member-global-surfaces.md` is out: a friend is added by exact handle only. | Product owner's scope. |
| D27 | Reports are stored first; the operator email goes to `FITOS_OPERATOR_EMAIL` (default `operator@fitos.local`, captured by Mailpit); a failed send is recorded on the report (`operator_emailed`) and does not fail it; there is no retry job. The reporter is never told the outcome and no report route exists besides creation. | Domain model; no console and no worker in the MVP. |
| D28 | The 12-month report retention runs as a sweep when a report is created and inside the purge function, with no scheduler. | The checklist asks for a tested retention job; a scheduler is out of the MVP stack. |
| D29 | Audit events: `visibility_changed`, `block_created`, `block_removed`, `report_created`, each with a random per-account pseudonym and no handle or email. The audit view is for propose 15. | Cross-cutting rule on audit; pseudonym stance of `release-readiness.md`. |
| D30 | Two notification types, `friend_request_received` and `friend_request_accepted`, both in the group `social`. A block deletes those of the pair. The page `/app/notificaciones` groups by group so that later modules add theirs. No retention limit is set in this propose. The web polls the unread count on load, on focus and every 60 seconds. | `member-global-surfaces.md`; the polling interval is not in the contract. |
| D31 | Export impact: the social graph and the filed reports join the export of propose 15; notifications are not exported. Deletion cascade as D09. Audit events as D29. | Cross-cutting rules for any new data. |
| D32 | The friend list shows the streak and this week's sessions of each friend as far as the friend shares them, ordered by handle. No ranking, count of followers or comparison. | `member-global-surfaces.md` Comunidad. |
| D33 | Review 2026-12-11 (revision `8cf0cf8`), decided autonomously by the orchestrator because it changes no product behavior: (a) the `invalid_handle` error body is `{error:{code:"invalid_handle", reason}}` with `reason` in length, format or reserved; (b) COM-033 is verified also by T03, COM-029 and COM-034 also by T04 and COM-035 also by T06, so T02 tests what it can observe and the later tasks extend the same tests (same names) with the clauses that need their routes; (c) T07 fitos-backend addresses T01 and re-pins the corrected contract. | Findings of T01 and T02, both non-blocking. |
| D34 | Review 2026-12-11 (revision `5675b26`), decided autonomously because it adds a verification and changes no product behavior: the 60 requests per minute per IP limit of PUT /community/handle and POST /community/friend-requests gets a case (COM-NEW ip-limit-writes) and the task T08 fitos-backend implements and tests it. | Finding of T02, non-blocking. |

## Notes

- Case IDs are provisional (`COM-R-NEW-<slug>`, `COM-NEW-<slug>`, `NAV-NEW-<slug>`) and become permanent at freeze: 12 requirements and 77 cases in COM, and 3 cases in NAV.
- The delta parses with the DSDD catalog grammar after provisional IDs are allocated; NAV-R01 is the only modified item.
- Rate limits reuse the in-memory style of the existing login throttle; a single backend process is assumed, as in the local MVP.
- The demo seed is not changed.
