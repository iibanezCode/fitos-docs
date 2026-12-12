# COM — Comunidad

## 4. Functional requirements


### COM-R01 · Handle
- **Statement:** A member MUST be able to set a handle of 3 to 30 characters that the server stores in lowercase, with only letters, digits, underscore and hyphen, a letter first, not in the reserved list and unique without regard to case; the first handle can be set at any time and later changes MUST be limited to one every 30 days; a released handle MUST resolve to the safe not-found.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/community/service.py:87 · set_handle



#### COM-001 · A handle is set and stored in lowercase
- **Type:** Success
- **Priority:** High
- **Given** a member without a handle
- **When** the member sets `Ana_Fit-9`
- **Then** the response is 200 with the handle `ana_fit-9`, `handle_changed_at` is null and the member can read it back
- **Verification:** Backend: Automated


#### COM-002 · An invalid handle is rejected
- **Type:** Failure
- **Given** a signed-in member
- **When** the member sets `ab`, a handle of 31 characters, `1ana`, `ana.fit`, `_ana` or `admin`
- **Then** each answer is 422 invalid_handle with reason length for `ab` and the 31 characters, format for `1ana`, `ana.fit` and `_ana`, and reserved for `admin`, and the handle is unchanged
- **Verification:** Backend: Automated


#### COM-003 · A taken handle is refused without regard to case
- **Type:** Failure
- **Given** a member who owns `ana` and another member without a handle
- **When** the other member sets `ANA`
- **Then** the response is 409 handle_taken and the first member keeps `ana`
- **Verification:** Backend: Automated


#### COM-004 · A handle changes once every 30 days
- **Type:** Success
- **Priority:** High
- **Given** a member who set `ana` on 2026-01-01 and changed it to `ana_fit` on 2026-01-05
- **When** the member sets `ana_two` on 2026-01-20 and again on 2026-02-04 at the same time of day as the last change
- **Then** the first answer is 429 handle_change_too_soon with available_from 2026-02-04 and the handle stays `ana_fit`, and the second answers 200 with `ana_two`
- **Verification:** Backend: Automated

### COM-R02 · Profile and per-field visibility
- **Statement:** The member MUST have a community profile of handle, the account display name, a generated initials avatar, an optional bio of at most 160 characters, and the visibility of display name, bio, training streak and this week's sessions, each `private`, `friends` or `public` and `private` for every field by default; `public` MUST be refused while the public-profile flag, off by default, is off; every visibility change MUST write an audit event; the member MUST be able to preview exactly what a friend and an anonymous visitor see.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/community/service.py:111 · save_profile



#### COM-005 · Every field is private by default
- **Type:** Success
- **Priority:** High
- **Given** a member who just set the handle `ana` and has the display name «Ana»
- **When** the member reads the community profile
- **Then** the response is 200 with bio null, display_name, bio, streak and weekly_sessions all `private`, public_profile_enabled false and handle_available_from null
- **Verification:** Backend: Automated


#### COM-006 · The profile and its visibility are saved
- **Type:** Success
- **Priority:** High
- **Given** a member with the handle `ana` and everything private
- **When** the member saves the bio «Entreno por las mañanas» and the visibility friends for display_name and streak
- **Then** the response is 200 with that bio, display_name and streak `friends`, bio and weekly_sessions still `private`, and the next read returns the same values
- **Verification:** Backend: Automated


#### COM-007 · An invalid profile is rejected
- **Type:** Failure
- **Given** a signed-in member
- **When** the member saves a bio of 161 characters and the visibility `everyone` for streak
- **Then** the response is 422 invalid_profile with the fields bio (too_long) and visibility streak (invalid_value) and nothing is saved, while a bio of exactly 160 characters is saved
- **Verification:** Backend: Automated


#### COM-008 · The public profile flag is off by default
- **Type:** Success
- **Priority:** High
- **Given** a backend started without FITOS_PUBLIC_PROFILE_ENABLED and another started with it set to `true`
- **When** a member reads the community profile in each
- **Then** public_profile_enabled is false in the first and true in the second
- **Verification:** Backend: Automated


#### COM-009 · Public visibility needs the flag
- **Type:** Failure
- **Priority:** High
- **Given** the flag off
- **When** the member saves the visibility `public` for display_name
- **Then** the response is 422 public_profile_disabled and nothing changes, and with the flag on the same request answers 200 with display_name `public`
- **Verification:** Backend: Automated


#### COM-010 · A visibility change is audited
- **Type:** Success
- **Given** a member with display_name `private`
- **When** the member changes display_name to `friends` and then saves the same value again
- **Then** exactly one visibility_changed audit event exists with the time and a pseudonym and no handle, email or note
- **Verification:** Backend: Automated


#### COM-011 · The avatar is generated initials
- **Type:** Success
- **Given** members with the display names «María José Pérez» and «Ana», a member with no display name and the handle `zed`, and a member named «Álvaro»
- **When** each reads the community profile
- **Then** the initials are MJ, A, Z and Á, and no route accepts a photo
- **Verification:** Backend: Automated

### COM-R03 · Allowlist and viewer projection
- **Statement:** The server MUST return to each viewer only the allowlisted fields that the viewer's relation allows (self, friend, none), with a hidden field absent and never zero; it MUST NOT expose weight, waist, measurements, nutrition, routines, imports, professional data or assistant content under any viewer or plan; a profile with nothing visible, an unknown handle, a released handle and a blocked member MUST all answer the same not-found, except that filing a report (COM-R06) still succeeds with a block in either direction; visibility and block MUST be re-checked on every request, responses MUST NOT be cached and MUST be marked noindex, and profile lookups, handle changes and friend requests MUST share one limit of 60 requests per minute per IP.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/community/profiles.py:34 · project

#### COM-012 · A friend sees the friends fields
- **Type:** Success
- **Priority:** High
- **Given** a member `ana` with display_name «Ana» `friends`, bio «Entreno por las mañanas» `private`, streak `friends` at 4 weeks and weekly_sessions `friends` at 2, and a friend `bea`
- **When** `bea` opens the profile of `ana`
- **Then** the response is 200 with handle `ana`, relation `friend`, display_name «Ana», initials A, streak_weeks 4 and sessions_this_week 2, and no bio key
- **Verification:** Backend: Automated


#### COM-013 · A private profile is invisible to a friend
- **Type:** Failure
- **Priority:** High
- **Given** a member `ana` with every field `private` and a friend `bea`
- **When** `bea` opens the profile of `ana` and of an unknown handle `nadie`
- **Then** both answers are 404 not_found with identical bodies and headers
- **Verification:** Backend: Automated


#### COM-014 · A non-friend sees only public fields
- **Type:** Success
- **Priority:** High
- **Given** the flag on, a member `ana` with display_name `public`, streak `friends` and bio `private`, and a signed-in member `cris` who is not a friend
- **When** `cris` opens the profile of `ana`
- **Then** the response is 200 with relation `none`, display_name and initials and no streak_weeks, bio or sessions_this_week
- **Verification:** Backend: Automated


#### COM-015 · An anonymous visitor sees public fields and noindex
- **Type:** Success
- **Priority:** High
- **Given** the flag on and a member `ana` with display_name `public` and weekly_sessions `public` at 3
- **When** an anonymous visitor without a cookie opens the profile of `ana`
- **Then** the response is 200 with display_name, initials and sessions_this_week 3, the headers include X-Robots-Tag `noindex, nofollow` and Cache-Control `private, no-store`, and a hidden field is absent
- **Verification:** Backend: Automated


#### COM-016 · With the flag off public means friends
- **Type:** Success
- **Priority:** High
- **Given** a member `ana` who saved display_name `public` while the flag was on, a friend `bea` and a non-friend `cris`, and the flag now off
- **When** an anonymous visitor, `cris` and `bea` open the profile of `ana`
- **Then** the first two answer 404 not_found and `bea` sees display_name
- **Verification:** Backend: Automated


#### COM-017 · The profile never exposes health data
- **Type:** Success
- **Priority:** High
- **Given** a member `ana` with every field `friends`, a weight of 78.4 kg, a waist of 84.0 cm, a target of 2200 kcal, a meal, a routine, an import and an assistant conversation, and a friend `bea`
- **When** `bea` opens the profile, lists friends and reads the preview of `ana`
- **Then** every body has only the keys handle, relation, display_name, initials, bio, streak_weeks and sessions_this_week, and none contains 78.4, 84.0 or 2200
- **Verification:** Backend: Automated


#### COM-018 · The streak and the week sessions come from training
- **Type:** Success
- **Given** a member `ana` in Europe/Madrid, a target of 3, four complete weeks of 3 sessions each, sessions on Monday 2026-01-05 and Wednesday 2026-01-07 and one on Sunday 2026-01-04, a clock on Thursday 2026-01-08 and streak and weekly_sessions `friends`
- **When** a friend opens the profile
- **Then** sessions_this_week is 2, streak_weeks is 4 and equals current_weeks of the training progress of `ana`, and a member without sessions shows 0 and 0
- **Verification:** Backend: Automated


#### COM-019 · The friend list shows what each friend shares
- **Type:** Success
- **Given** friends `bea` with streak `friends` at 2 weeks and bio `private`, and `cris` with everything `private`
- **When** the member lists friends
- **Then** both appear ordered by handle, `bea` with streak_weeks 2 and no bio, and `cris` with an empty profile
- **Verification:** Backend: Automated


#### COM-020 · The preview shows exactly what a visitor sees
- **Type:** Success
- **Given** a member `ana` with display_name `public`, streak `friends` and the flag on
- **When** the member asks the preview as `public` and as `friend`, and a stranger and a friend open the real profile
- **Then** the public preview equals the stranger body without relation, the friend preview equals the friend body without relation and includes streak_weeks, and a member with every field private gets visible false and profile null from both previews
- **Verification:** Backend: Automated


#### COM-021 · The owner sees all fields of their own profile
- **Type:** Success
- **Given** a member `ana` with every field `private`
- **When** the member opens `/community/profiles/ana`
- **Then** the response is 200 with relation `self` and every allowlisted field
- **Verification:** Backend: Automated


#### COM-022 · Profile lookups are rate-limited per IP
- **Type:** Failure
- **Given** one client IP
- **When** it sends 61 profile lookups within one minute and one more after the minute
- **Then** the 61st answers 429 rate_limited with retry_after_s above 0 and the next minute answers normally
- **Verification:** Backend: Automated


#### COM-023 · A released handle is not found
- **Type:** Failure
- **Given** a member who changed `ana` to `ana_fit` and a friend `bea`
- **When** `bea` opens `/community/profiles/ana`
- **Then** the response is 404 not_found and there is no redirect to the new handle
- **Verification:** Backend: Automated


#### COM-078 · Handle changes and friend requests are rate-limited per IP
- **Type:** Failure
- **Given** a signed-in member and one client IP that already made 60 calls in the current minute across PUT /community/handle with the handle the member already has and POST /community/friend-requests to an unknown handle
- **When** the same IP makes a 61st call to either route, and then another call after the minute has passed
- **Then** the 61st answers 429 rate_limited with retry_after_s above 0 and changes nothing, the calls before it answered normally, and the call after the minute answers normally
- **Verification:** Backend: Automated

### COM-R04 · Friend requests and friendships
- **Statement:** Friendships MUST be mutual and created only when the recipient accepts a request sent to an exact handle; the sender MUST need a handle; the member MUST be able to accept, decline, cancel and remove; requests MUST be limited to 10 per member per 24 hours and 3 per target per 30 days, and a member MUST have at most 100 friends; there MUST be no followers, feed, ranking, comments, messaging, search or directory.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/community/friends.py:76 · send_request



#### COM-024 · A friend request is sent by handle
- **Type:** Success
- **Priority:** High
- **Given** members `ana` and `bea` with handles
- **When** `ana` sends a request to `bea`
- **Then** the response is 201 with status pending and to.handle `bea`, the outgoing list of `ana` holds it and the incoming list of `bea` holds it with from.handle `ana` and no display name
- **Verification:** Backend: Automated


#### COM-025 · A request needs the sender handle
- **Type:** Failure
- **Given** a member without a handle and a member `bea`
- **When** the first sends a request to `bea`
- **Then** the response is 409 handle_required and nothing is created
- **Verification:** Backend: Automated


#### COM-026 · A request to nobody or to oneself is refused
- **Type:** Failure
- **Given** a member `ana`
- **When** `ana` sends a request to `nadie` and to `ana`
- **Then** the first is 404 not_found and the second 422 self_request
- **Verification:** Backend: Automated


#### COM-027 · Duplicate requests and friends are refused
- **Type:** Failure
- **Given** a pending request from `ana` to `bea`, a pending request from `dan` to `ana` and friends `ana` and `eli`
- **When** `ana` sends again to `bea`, sends to `dan` and sends to `eli`
- **Then** the answers are 409 request_exists with the request id, 409 request_incoming with the request id and 409 already_friends, and no request is created
- **Verification:** Backend: Automated


#### COM-028 · A request is accepted and both become friends
- **Type:** Success
- **Priority:** High
- **Given** a pending request from `ana` to `bea`
- **When** `bea` accepts it
- **Then** the response is 200 with handle `ana` and a date, both members list each other as friends and the request is in neither list
- **Verification:** Backend: Automated · Web: Automated


#### COM-029 · A declined request is not announced
- **Type:** Success
- **Given** a pending request from `ana` to `bea`
- **When** `bea` declines it
- **Then** the response is 204, there is no friendship, the outgoing list of `ana` no longer shows it and `ana` has no notification about it
- **Verification:** Backend: Automated


#### COM-030 · A sender cancels a request
- **Type:** Success
- **Given** a pending request from `ana` to `bea`
- **When** `ana` cancels it and `bea` tries to accept it afterwards
- **Then** the cancel answers 204, the incoming list of `bea` is empty, and the accept answers 404
- **Verification:** Backend: Automated · Web: Automated


#### COM-031 · Requests are limited per day and per target
- **Type:** Failure
- **Priority:** High
- **Given** a member who sent 10 requests to 10 members in 24 hours, and another member who sent three requests to `bea` that `bea` declined on 2026-01-01, 2026-01-03 and 2026-01-10, each at 12:00
- **When** the first sends an 11th request, and the second sends a 4th to `bea` on 2026-01-20 and a 5th on 2026-02-04 at 12:00
- **Then** the 11th answers 429 rate_limited with scope daily, the 4th answers 429 rate_limited with scope target, and the one on 2026-02-04 answers 201
- **Verification:** Backend: Automated


#### COM-032 · A member has at most 100 friends
- **Type:** Failure
- **Given** a member with 100 friends and a pending request from a 101st member
- **When** the 101st accepts it and the member sends another request
- **Then** both answers are 409 friend_limit and the friend count stays 100
- **Verification:** Backend: Automated


#### COM-033 · Friends are listed by handle without ranking
- **Type:** Success
- **Given** friends `dan`, `bea` and `cris` accepted in that order
- **When** the member lists friends
- **Then** the items are `bea`, `cris`, `dan` in that order, each with a since date, and the response has no rank, score or count of followers
- **Verification:** Backend: Automated


#### COM-034 · A friend is removed for both
- **Type:** Success
- **Given** members `ana` and `bea` who are friends
- **When** `ana` removes `bea`
- **Then** the response is 204, neither lists the other, neither is notified, and `bea` opening the profile of `ana` gets 404 when `ana` shares nothing with non-friends
- **Verification:** Backend: Automated · Web: Automated


#### COM-035 · There are no followers, feed, search or messages
- **Type:** Success
- **Given** the backend API schema
- **When** the paths under /community and /notifications are listed
- **Then** they are exactly the routes of the community contract and none concerns followers, feed, ranking, comments, messages, search or a directory
- **Verification:** Backend: Automated

### COM-R05 · Blocks
- **Statement:** A block MUST take effect immediately in both directions: it MUST remove the friendship and the pending requests, hide both profiles, delete the social notifications of the pair and prevent new requests, without telling the blocked member; the blocker MUST be able to list and remove blocks, and removing one MUST NOT restore the friendship; a block MUST NOT stop either member from filing a report against the other (see COM-R06).
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/community/blocks.py:21 · create

#### COM-036 · A block works at once in both directions
- **Type:** Success
- **Priority:** High
- **Given** friends `ana` and `bea`, a pending request from `cris` to `ana` and one from `ana` to `dan`
- **When** `ana` blocks `bea`, `cris` and `dan`
- **Then** each answer is 204, no friendship or pending request remains, `bea` opening `ana` and `ana` opening `bea` both get 404 not_found, and neither lists the other
- **Verification:** Backend: Automated


#### COM-037 · A block prevents requests
- **Type:** Failure
- **Given** `ana` who blocked `bea`
- **When** `bea` sends a request to `ana` and `ana` sends one to `bea`
- **Then** `bea` gets 404 not_found, the same as for an unknown handle, and `ana` gets 409 blocked
- **Verification:** Backend: Automated


#### COM-038 · Blocks are listed and removed
- **Type:** Success
- **Given** `ana` who blocked `bea` and `cris` in that order
- **When** `ana` lists blocks, removes the block on `bea` and lists again
- **Then** the first list shows `cris` then `bea`, the removal answers 204, the second list shows `cris` only and `ana` and `bea` are not friends again
- **Verification:** Backend: Automated


#### COM-039 · Blocking oneself is refused and repeating is harmless
- **Type:** Failure
- **Given** a member `ana`
- **When** `ana` blocks `ana`, blocks `nadie` and blocks `bea` twice
- **Then** the answers are 422 self_block, 404 not_found, 204 and 204, with one block of `bea`
- **Verification:** Backend: Automated


#### COM-040 · A block deletes the notifications of the pair
- **Type:** Success
- **Given** `bea` with an unread friend_request_received from `ana` and `ana` with an unread friend_request_accepted from `bea`
- **When** `bea` blocks `ana`
- **Then** both notifications are gone and both unread counts decrease by one
- **Verification:** Backend: Automated


#### COM-041 · The blocked list lets the member unblock
- **Type:** Success
- **Given** a member with the blocks `bea` and `cris`
- **When** the member opens the blocked list and removes `bea`
- **Then** the list shows `bea` and `cris`, removing `bea` leaves `cris`, no reason is shown, and the block action asks for confirmation that says friends and requests are removed
- **Verification:** Web: Automated

### COM-R06 · Reports and audit
- **Statement:** A member MUST be able to report another member with a reason and an optional note of at most 500 characters, also when a block exists in either direction between them, answering not-found only for an unknown handle; reports MUST be limited to 5 per member per 24 hours and one open report per reporter and reported member; each report MUST be stored open with a snapshot of what the reporter could see, MUST write an audit event with pseudonyms only, MUST email the operator and MUST NOT notify anyone or change visibility, a friendship or a block; the reporter MUST get only a generic confirmation; reports and their snapshots MUST be deleted after 12 months; there MUST be no administration console or admin role; blocks and visibility changes MUST also be audited.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/community/reports.py:55 · create

#### COM-042 · A report is filed
- **Type:** Success
- **Priority:** High
- **Given** members `ana` and `bea`
- **When** `ana` reports `bea` for harassment with the note «Mensajes ofensivos»
- **Then** the response is 201 with an id and nothing else, and `ana` is told only that the report was received
- **Verification:** Backend: Automated


#### COM-043 · A report is stored open with a snapshot and audit
- **Type:** Success
- **Priority:** High
- **Given** `bea` with display_name `friends` and `ana` as her friend
- **When** `ana` reports `bea` for spam
- **Then** one report exists with state open, reported_handle `bea`, the snapshot holding what `ana` saw, one report_created audit event with pseudonyms only, and the friendship, visibility and blocks unchanged
- **Verification:** Backend: Automated


#### COM-044 · An invalid report is rejected
- **Type:** Failure
- **Given** a member `ana`
- **When** `ana` reports `bea` with the reason `rude`, with a note of 501 characters, reports herself and reports `nadie`
- **Then** the answers are 422 invalid_report with reason invalid_value, 422 invalid_report with note too_long, 422 self_report and 404 not_found, and nothing is stored
- **Verification:** Backend: Automated


#### COM-045 · Reports are limited per day and per target
- **Type:** Failure
- **Priority:** High
- **Given** a member who reported 5 different members in 24 hours, and another who has an open report against `bea`
- **When** the first reports a 6th member and the second reports `bea` again
- **Then** the first answer is 429 rate_limited with scope daily and the second is 409 report_open with the id of the open one
- **Verification:** Backend: Automated


#### COM-046 · A report is never announced or acted on
- **Type:** Success
- **Given** a report of `ana` against `bea` that the operator then marks actioned in the database
- **When** both members read notifications and `ana` looks for her reports
- **Then** neither has a notification about it, no route lists or reads reports, and the visibility and friendships of both are unchanged
- **Verification:** Backend: Automated


#### COM-047 · A report is deleted after 12 months
- **Type:** Success
- **Given** a report created on 2026-01-15 at 12:00
- **When** the retention sweep runs on 2027-01-15 at 11:00 and at 13:00
- **Then** the report and its snapshot exist after the first and are deleted after the second
- **Verification:** Backend: Automated


#### COM-048 · Blocks are audited
- **Type:** Success
- **Given** a member `ana` and `bea`
- **When** `ana` blocks `bea` and removes the block
- **Then** a block_created and a block_removed audit event exist with the times and pseudonyms of both and no handle
- **Verification:** Backend: Automated


#### COM-079 · A report works with a block in either direction
- **Type:** Success
- **Priority:** High
- **Given** the members `ana` and `bea`, with a block between them in one direction and then in the other
- **When** `ana` reports `bea` and then `bea` reports `ana`
- **Then** both answers are 201, each report is stored open with its audit and with a null snapshot, because the reporter could see nothing of the reported member at that moment, and neither member is notified
- **Verification:** Backend: Automated

### COM-R07 · Operator email
- **Statement:** Creating a report MUST send an email to `FITOS_OPERATOR_EMAIL`, `operator@fitos.local` by default, with the report id, reason, note, both handles, the snapshot and the time; a failed send MUST NOT fail or lose the report and MUST be recorded on it; no other community event MUST send email.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/community/reports.py:98 · notify_operator



#### COM-049 · The operator receives the report
- **Type:** Success
- **Priority:** High
- **Given** FITOS_OPERATOR_EMAIL set to `ops@example.test`
- **When** `ana` reports `bea` for impersonation with the note «Usa mi foto»
- **Then** one email goes to `ops@example.test` with the subject «[FitOS] Nuevo reporte» and the report id, the report has operator_emailed true, and the body with impersonation, the note, both handles, the snapshot and the time
- **Verification:** Backend: Automated


#### COM-050 · The operator address has a local default
- **Type:** Success
- **Given** a backend without FITOS_OPERATOR_EMAIL
- **When** a report is created
- **Then** the email goes to `operator@fitos.local` through the SMTP host of the backend
- **Verification:** Backend: Automated


#### COM-051 · A failed email does not lose the report
- **Type:** Failure
- **Priority:** High
- **Given** a mail server that refuses the connection
- **When** `ana` reports `bea`
- **Then** the response is 201, the report exists with operator_emailed false and the audit event exists
- **Verification:** Backend: Automated


#### COM-052 · Social events send no email
- **Type:** Success
- **Given** two members
- **When** a request is sent, accepted, declined, cancelled, a friend is removed and a block is made
- **Then** no email is sent to either member or to the operator
- **Verification:** Backend: Automated

### COM-R08 · Notifications and the bell
- **Statement:** Friend requests and their acceptance MUST create in-app notifications in the social group and no other community event MUST create a notification; the member MUST be able to list them newest first in pages, read the single unread count and mark some or all as read; the bell MUST show one unread count with no per-type badges, capped as 99+, and `/app/notificaciones` MUST list the notifications grouped by type with a mark-all-read action and an empty state; there MUST be no streak-pressure notification.
- **Evidence** (internal):
  - fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/community/notifications.py:16 · notify
  - fitos-web@7bd82e73bd49fe25e8aab4d21a616444ae587e33 app/community/Bell.tsx:6 · Bell

#### COM-053 · A request notifies the recipient
- **Type:** Success
- **Priority:** High
- **Given** members `ana` and `bea`
- **When** `ana` sends a request to `bea`
- **Then** `bea` has one notification friend_request_received in the group social with payload request_id and handle `ana`, unread, and unread_count is 1
- **Verification:** Backend: Automated


#### COM-054 · An acceptance notifies the sender
- **Type:** Success
- **Given** a pending request from `ana` to `bea`
- **When** `bea` accepts it
- **Then** `ana` has a notification friend_request_accepted with handle `bea` and `bea` has no new one
- **Verification:** Backend: Automated


#### COM-055 · Notifications are marked read
- **Type:** Success
- **Given** a member with 3 unread notifications and a notification of another member
- **When** the member marks one id, then all, and then sends the id of the other member, both ids and all, and neither
- **Then** the unread count goes 3, 2, 0, the foreign id answers 404 with nothing changed, and both or neither answer 422 invalid_request
- **Verification:** Backend: Automated


#### COM-056 · Notifications are paged newest first
- **Type:** Success
- **Given** a member with 25 notifications
- **When** the member lists with no limit, follows next_cursor, asks limit 50, and asks limit 0 and 51
- **Then** the first page has 20 items newest first with a next_cursor, the second has 5 with next_cursor null, limit 50 returns 25, and limit 0 and 51 answer 422 invalid_request
- **Verification:** Backend: Automated


#### COM-057 · The bell shows one unread count
- **Type:** Success
- **Priority:** High
- **Given** a member with 0, 3 and 120 unread notifications of different types
- **When** the member opens the app in each case
- **Then** the bell shows no badge, «3» and «99+», its accessible name says «Notificaciones, 3 sin leer», and there is no badge per type
- **Verification:** Web: Automated


#### COM-058 · The notifications page groups by type
- **Type:** Success
- **Given** a member with 2 unread friend request notifications and 1 read acceptance
- **When** the member opens /app/notificaciones and presses «Marcar todo como leído»
- **Then** the page lists them under Social newest first, the unread ones are marked, after the action the bell has no badge, and a member with none sees «No tienes notificaciones»
- **Verification:** Web: Automated

### COM-R09 · Account deletion cascade
- **Statement:** The backend MUST provide a purge of a member's community data that deletes the profile and handle, friend requests, friendships, blocks made and received and notifications, keeps other members' data intact and anonymizes the reports involving the member, keeping only the id, reason, state and date, with the audit events left under their pseudonym; propose 15 MUST call it when account deletion is built.
- **Evidence** (internal): fitos-backend@b8abd3a0cdcd4865957973c27781c80cc5a14d7d app/community/purge.py:7 · purge_member_community



#### COM-059 · The purge removes the community data
- **Type:** Success
- **Priority:** High
- **Given** a member `ana` with a profile, 2 friends, a pending request each way, a block made and one received and 3 notifications
- **When** the purge of the community data of `ana` runs
- **Then** her profile, handle, requests, friendships, blocks made and received and notifications are gone, her friends no longer list her, and `ana` is free as a handle for another member
- **Verification:** Backend: Automated


#### COM-060 · The purge anonymizes the reports
- **Type:** Success
- **Priority:** High
- **Given** `ana` who filed a report against `bea` with a note, and `cris` who filed one against `ana`
- **When** the purge of `ana` runs
- **Then** both reports remain with only id, reason, state and created_at, with no reporter, reported, reported_handle, snapshot or note, and the audit events remain under their pseudonyms
- **Verification:** Backend: Automated


#### COM-061 · The purge leaves others untouched
- **Type:** Success
- **Given** members `ana`, `bea` and `cris`, `bea` and `cris` being friends with a profile each
- **When** the purge of `ana` runs
- **Then** `bea` and `cris` keep their profile, friendship, blocks of others and notifications unrelated to `ana`
- **Verification:** Backend: Automated

### COM-R10 · Comunidad screens
- **Statement:** Comunidad MUST be a global surface at `/app/comunidad` with the own profile and its visibility controls, the handle form, the preview, the friend list, the requests and the add-friend form by exact handle, and a blocked list; every action MUST explain failures in Spanish, destructive actions (remove friend, block, report) MUST be confirmed with their consequences, a gated option MUST explain why it is unavailable, and there MUST be no ranking, follower count or playful language; the public page `/u/[handle]` MUST show only the projection, MUST be `noindex` and MUST show the same safe not-found for every unavailable profile.
- **Evidence** (internal): fitos-web@7bd82e73bd49fe25e8aab4d21a616444ae587e33 app/community/Comunidad.tsx:16 · Comunidad



#### COM-062 · Comunidad shows loading, empty, error and saved states
- **Type:** Success
- **Priority:** High
- **Given** a member with the handle `ana`, everything private and no friends, and a failing request
- **When** the member opens /app/comunidad, then the request fails
- **Then** the profile summary shows `@ana` with the chip «Privado», the friends area says «Aún no tienes amigos» with the add form and no ranking, a loading state shows while it loads, and a failure shows an error with Reintentar
- **Verification:** Web: Automated


#### COM-063 · The handle form explains each failure
- **Type:** Failure
- **Given** a member who opens the handle form
- **When** the server answers invalid_handle length, format, reserved, handle_taken and handle_change_too_soon with available_from 2026-02-04
- **Then** each shows its own Spanish message, the last says «Podrás cambiarlo el 4 de febrero de 2026», and a first handle is described as changeable once every 30 days
- **Verification:** Web: Automated


#### COM-064 · Visibility controls save and explain the gate
- **Type:** Success
- **Priority:** High
- **Given** a member with the flag off and everything private
- **When** the member changes bio to «Amigos» and opens the option «Público» of display name
- **Then** the change shows «Guardado» next to the field, the option «Público» is disabled with the text that public profiles are not available yet, and no helper copy promises it
- **Verification:** Web: Automated


#### COM-065 · Adding a friend explains each answer
- **Type:** Success
- **Given** a member who types `Bea` in the add form
- **When** the server answers 201, 404 not_found, 409 request_exists, 409 already_friends, 409 handle_required, 422 self_request and 429 rate_limited
- **Then** each shows its own message, the 201 shows «Solicitud enviada a @bea», the form never offers a search or suggestions, and 409 handle_required points to the handle form
- **Verification:** Web: Automated


#### COM-066 · Requests show their direction
- **Type:** Success
- **Given** a member with 1 incoming request from `bea` and 1 outgoing to `cris`
- **When** the member opens the requests
- **Then** the incoming one offers Aceptar and Rechazar, the outgoing one offers Cancelar, each is labeled by direction and shows only the handle, and accepting moves `bea` to the friend list
- **Verification:** Web: Automated


#### COM-067 · The preview shows what others see
- **Type:** Success
- **Given** a member with display_name `friends` and bio `private`
- **When** the member opens the preview as «Amigos» and as «Público»
- **Then** the first shows the display name and initials and no bio, the second shows «Nadie ve nada todavía» with an enable action, and the preview text says it is exactly what a visitor sees
- **Verification:** Web: Automated


#### COM-068 · Removing a friend asks for confirmation
- **Type:** Success
- **Given** a member with the friend `bea`
- **When** the member chooses Quitar amigo and then confirms
- **Then** the sheet says that both stop being friends and that `bea` is not told, nothing is removed until the confirmation, and the friend then leaves the list
- **Verification:** Web: Automated


#### COM-069 · The block sheet explains its consequences
- **Type:** Success
- **Priority:** High
- **Given** a member on the row of the friend `bea`
- **When** the member chooses Bloquear
- **Then** a modal sheet with a focus trap, closed by Escape and returning the focus to its button says friendship and requests are removed, neither sees the other and it can be undone from the blocked list, `bea` is not told, and nothing happens until the confirmation
- **Verification:** Web: Automated

#### COM-070 · The report sheet collects a reason and confirms generically
- **Type:** Success
- **Given** a member who opens Reportar on the profile of `bea`
- **When** the member picks the reason Spam, types a note of 501 characters, shortens it and sends it
- **Then** a modal sheet with a focus trap, closed by Escape and returning the focus to its button offers the five reasons, the note counter stops at 500, a successful send shows «Hemos recibido tu reporte» without any outcome, and 409 report_open and 429 rate_limited show their own messages
- **Verification:** Web: Automated

#### COM-071 · The public page shows the projection
- **Type:** Success
- **Priority:** High
- **Given** a visitor who opens /u/ana for a member with display_name `public`, streak `public` at 4 weeks and bio `private`
- **When** the page loads
- **Then** it shows «Ana», the initials avatar and «4 semanas de racha», no bio and no health data, and a signed-in viewer sees Añadir amigo, Bloquear and Reportar while an anonymous one sees an invitation to sign in
- **Verification:** Web: Automated


#### COM-072 · Every unavailable profile shows the same page
- **Type:** Failure
- **Priority:** High
- **Given** visits to /u/nadie, to a private profile and to a blocked member
- **When** each page loads
- **Then** all show the same «Este perfil no está disponible» with a way back and no hint of which case it is
- **Verification:** Web: Automated


#### COM-073 · The public page is noindex
- **Type:** Success
- **Given** the page /u/ana
- **When** it is rendered
- **Then** its head holds robots `noindex, nofollow`, the web sends X-Robots-Tag `noindex, nofollow` for /u/, and the app has no sitemap entry for it
- **Verification:** Web: Automated


#### COM-080 · A friend row keeps its handle and avatar
- **Type:** Success
- **Given** a friend with the handle `agente_cv1`
- **When** Amigos shows the row at 390, 360 and 1280 px
- **Then** the handle is one unbroken text, the avatar keeps its size, and Quitar, Bloquear and Reportar are behind a single Más acciones control of at least 44 px
- **Verification:** Web: Automated


#### COM-081 · A member sees their own public page without a biography
- **Type:** Success
- **Given** a member with no biography who opens their own page /u/<handle>
- **When** the page loads and the API answers 200 with the relation self and a null bio
- **Then** the page shows the name, the initials avatar and what the member shares, with no error message
- **Verification:** Web: Automated

### COM-R11 · Concept and accessibility
- **Statement:** Comunidad MUST have an accepted concept at 390 and 1280 px in light and dark, with empty, loading, error and saved states, covering the friend list, requests, public profile preview, privacy controls, block and report sheets, the private state and the safe not-found; every screen MUST work at 390, 768 and 1280 px, in both themes and at 200% zoom.
- **Evidence** (internal): fitos-web@7bd82e73bd49fe25e8aab4d21a616444ae587e33 docs/design/concepts/14/manifest.json:1



#### COM-074 · The concept files are complete
- **Type:** Success
- **Given** the concept manifest of Comunidad
- **When** the design gates test reads it
- **Then** it lists the Comunidad concepts with viewports 390 and 1280, themes light and dark, the states empty, loading, error and saved, Spanish copy, semantic tokens and no hex colors
- **Verification:** Web: Automated

#### COM-075 · The Comunidad concepts are accepted
- **Type:** Success
- **Priority:** High
- **Given** the concepts of Comunidad: friend list without rank, requests, public profile preview, privacy controls, block and report sheets, the private state and the safe not-found
- **When** they are reviewed against the design gates and DESIGN.md
- **Then** each meets the gates with no playful or gamified language, reuses the canvas, cards and scale, and is listed in DESIGN.md generatedConcepts with an acceptance date
- **Verification:** Web: Manual

#### COM-076 · Comunidad works at every width and theme
- **Type:** Success
- **Priority:** High
- **Given** Comunidad and the public page built
- **When** they are used at 390, 360, 768 and 1280 px, in light and dark and at 200% zoom, including the friend rows and the Bloquear and Reportar sheets
- **Then** no screen overflows horizontally or loses an action, a handle stays on one line and is shortened with an ellipsis when it does not fit, in Amigos, Solicitudes and Miembros bloqueados, the date of a request stays on one line or under its handle and never breaks into several lines, also at 768 px, avatars keep their size with the initials centred, the sheets are modal, text stays legible and focus order follows the visual order
- **Verification:** Web: Manual

### COM-R12 · Environment settings
- **Statement:** The compose project MUST pass `FITOS_OPERATOR_EMAIL` and `FITOS_PUBLIC_PROFILE_ENABLED` to the backend only, with `.env.example` documenting both and the flag off by default.
- **Evidence** (internal): fitos-infra@ed7fae69ccdc82339ab4e8811824ea13705fa720 compose.yaml:15 · backend.environment.FITOS_OPERATOR_EMAIL


#### COM-077 · Compose passes the community settings
- **Type:** Success
- **Given** the compose project and `.env.example`
- **When** the stack starts with and without the variables
- **Then** the backend receives FITOS_OPERATOR_EMAIL, defaulting to operator@fitos.local, and FITOS_PUBLIC_PROFILE_ENABLED, defaulting to false, the web receives neither, and `.env.example` documents both
- **Verification:** Infra: Manual


## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.8.0 | v0.8.0 | Delivery | COM-001, COM-002, COM-003, COM-004, COM-005, COM-006, COM-007, COM-008, COM-009, COM-010, COM-011, COM-012, COM-013, COM-014, COM-015, COM-016, COM-017, COM-018, COM-019, COM-020, COM-021, COM-022, COM-023, COM-024, COM-025, COM-026, COM-027, COM-028, COM-029, COM-030, COM-031, COM-032, COM-033, COM-034, COM-035, COM-036, COM-037, COM-038, COM-039, COM-040, COM-041, COM-042, COM-043, COM-044, COM-045, COM-046, COM-047, COM-048, COM-049, COM-050, COM-051, COM-052, COM-053, COM-054, COM-055, COM-056, COM-057, COM-058, COM-059, COM-060, COM-061, COM-062, COM-063, COM-064, COM-065, COM-066, COM-067, COM-068, COM-069, COM-070, COM-071, COM-072, COM-073, COM-074, COM-075, COM-076, COM-077, COM-078, COM-R01, COM-R02, COM-R03, COM-R04, COM-R05, COM-R06, COM-R07, COM-R08, COM-R09, COM-R10, COM-R11, COM-R12 |
| v0.9.1 | v0.9.1 | Delivery | COM-069, COM-070, COM-076, COM-079, COM-080, COM-081 |
| v0.9.2 | v0.9.2 | Delivery | COM-074, COM-075, COM-R03, COM-R05, COM-R06, COM-R08 |
