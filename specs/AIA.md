# AIA — AI assistant

## 4. Functional requirements


### AIA-R01 · Flag and status
- **Statement:** The assistant MUST be off unless `FITOS_AI_ASSISTANT_ENABLED` is `true`, `GET /ai/status` MUST report the state without ever exposing the key, and the app MUST start and work without any AI variable.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/config.py:53 · load_config
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/router.py:33 · status



#### AIA-001 · With the flag off every assistant route is refused
- **Type:** Failure
- **Priority:** High
- **Given** the flag is not `true`
- **When** a signed-in member calls any assistant route except status or opens Asistente
- **Then** each route answers 403 assistant_disabled without calling the provider, and Asistente explains that the assistant is off with the input disabled while the top bar button stays visible
- **Verification:** Backend: Automated


#### AIA-002 · Status reports the state without the key
- **Type:** Success
- **Given** a signed-in member and a configured key
- **When** the member calls GET /ai/status with the flag on and with it off
- **Then** both answer 200 with enabled, provider and configured, no field contains the key, and a request without a session answers 401
- **Verification:** Backend: Automated


#### AIA-003 · A missing key or a bad configuration degrades the turn
- **Type:** Failure
- **Priority:** High
- **Given** the flag on and the real provider without a key, or with a malformed base URL or an empty model
- **When** the member sends a message
- **Then** the answer is degraded with missing_api_key or invalid_configuration and its constant Spanish message, the provider is not called and the rest of the app works
- **Verification:** Backend: Automated


#### AIA-004 · The fake provider needs no key
- **Type:** Success
- **Given** the flag on and FITOS_AI_PROVIDER set to fake with no key
- **When** the member reads the status and sends a message
- **Then** configured is true and the turn is answered with no network call
- **Verification:** Backend: Automated

### AIA-R02 · Safe degradation
- **Statement:** Every provider failure MUST end in a constant, machine-readable degradation, a failed turn MUST NOT be stored or reused as context, and no response or log MUST carry a key, prompt, raw provider body or stack trace.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/degradation.py:19 · Degraded
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/service.py:35 · run_turn



#### AIA-005 · Each provider failure maps to its code
- **Type:** Failure
- **Priority:** High
- **Given** the flag on and a provider that fails
- **When** the failure is 429, 401 or 403, 5xx, 408, a network error or timeout, or an empty or malformed output
- **Then** the answer is degraded with quota_exhausted, invalid_api_key, provider_unavailable or provider_error respectively, each with a constant Spanish message, and the provider is called once with no retry
- **Verification:** Backend: Automated


#### AIA-006 · A failed turn is not stored or reused
- **Type:** Failure
- **Given** a conversation whose last turn was degraded
- **When** the member sends the next message
- **Then** the failed user message is not in the conversation and the provider call does not include it
- **Verification:** Backend: Automated


#### AIA-007 · Responses and logs carry no secrets or content
- **Type:** Success
- **Priority:** High
- **Given** a turn that succeeds and another that fails
- **When** the responses and the logs of both are inspected
- **Then** none contains the key, the prompt, the raw provider body, a stack trace, member notes or free text, and the usage log has only operation, provider, model, latency, token counts and acceptance
- **Verification:** Backend: Automated


#### AIA-008 · The degraded state is announced and the draft kept
- **Type:** Failure
- **Given** Asistente with a typed message
- **When** the turn answers degraded
- **Then** the constant message is shown and announced accessibly, the typed text is kept for resending and logging a workout, a meal or a weigh-in still works
- **Verification:** Web: Automated

### AIA-R03 · Private conversations
- **Statement:** A member MUST be able to create, list, read and delete their own conversations, titled from the first message, and no member MUST reach another member's conversations.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/conversations.py:21 · owned
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/router.py:38 · create



#### AIA-009 · Conversations are listed newest first with a title
- **Type:** Success
- **Given** a member with conversations whose first messages are longer than 60 characters, and an empty conversation
- **When** the member creates a conversation and lists them
- **Then** the new conversation answers 201, the list is ordered by last message, each title is the first 60 characters of its first message set by the server, and the empty one is not listed
- **Verification:** Backend: Automated


#### AIA-010 · A conversation is read with its messages in order
- **Type:** Success
- **Given** a conversation with several turns
- **When** the member reads it
- **Then** the messages come in the order they were sent with text, figures, sources and action
- **Verification:** Backend: Automated


#### AIA-011 · Conversations are private
- **Type:** Failure
- **Priority:** High
- **Given** a conversation of another member
- **When** a member reads, writes to or deletes it
- **Then** each request answers 404 and nothing changes
- **Verification:** Backend: Automated


#### AIA-012 · Deleting a conversation asks for confirmation
- **Type:** Success
- **Given** a conversation with messages and actions of any status
- **When** the member deletes it and, in another attempt, cancels the confirmation
- **Then** confirming answers 204 and removes its messages and actions while cancelling deletes nothing, and the food and routine records already saved stay
- **Verification:** Backend: Automated · Web: Automated

### AIA-R04 · Read-only chat turn
- **Statement:** A chat turn MUST plan with the model, run only allowlisted read tools over the signed-in member's data for a range of at most 90 days ending no later than today in the profile timezone, and answer from those results.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/service.py:35 · run_turn
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/read_tools.py:41 · resolve_range



#### AIA-013 · A workout question is answered with figures and range
- **Type:** Success
- **Priority:** High
- **Given** a member with sessions in the last 30 days
- **When** the member asks how many sessions they did this month
- **Then** the reply carries the range, figures computed in code from workout_summary and the sessions as sources, and the screen shows the figures list
- **Verification:** Backend: Automated


#### AIA-014 · A nutrition question is answered with figures and range
- **Type:** Success
- **Priority:** High
- **Given** a member with entries on several days
- **When** the member asks for their average protein this week
- **Then** the reply carries the range, totals and daily averages in the profile timezone from nutrition_summary and the days as nutrition_day sources
- **Verification:** Backend: Automated


#### AIA-015 · An invalid range is refused to the model
- **Type:** Failure
- **Given** a plan asking for a range
- **When** the range spans more than 90 days, ends after today or starts after it ends
- **Then** the tool answers invalid_range, no data outside a valid range is read and the reply says the range is not available
- **Verification:** Backend: Automated


#### AIA-016 · Missing data is stated and not invented
- **Type:** Success
- **Given** a member with no sessions or meals in the range
- **When** the member asks about that range
- **Then** the text says there is no data, the figures are absent and no zero is shown in their place
- **Verification:** Backend: Automated


#### AIA-017 · Food and exercise searches stay in their own scope
- **Type:** Success
- **Given** a member with Avena among their foods and the seeded catalog
- **When** the model searches a food and an exercise
- **Then** find_food looks only in the member foods, find_exercise only in the seeded catalog, and a query with no match is reported as such
- **Verification:** Backend: Automated


#### AIA-018 · Tools outside the allowlist or other members are ignored
- **Type:** Failure
- **Priority:** High
- **Given** a plan that asks for an unknown tool or for another member id
- **When** the turn runs
- **Then** the tool is not run, only the signed-in member data is read and the turn continues without it
- **Verification:** Backend: Automated

### AIA-R05 · Figures and sources from the server
- **Statement:** Every number in a reply MUST come from the figures of the turn or its range, figures and sources MUST be rebuilt from server data, and the model MUST receive only the data needed to answer.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/turn.py:118 · allowed_numbers
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/turn.py:150 · filter_sources



#### AIA-019 · A reply with an unknown number is discarded
- **Type:** Failure
- **Priority:** High
- **Given** a model reply
- **When** it contains a number that is not in the figures of the turn or its range, and in another turn only numbers that are
- **Then** the first is discarded as provider_error inside a degraded answer, the user turn is not stored and no figures are shown, and the second is delivered
- **Verification:** Backend: Automated


#### AIA-020 · Figures and sources are rebuilt on the server
- **Type:** Success
- **Given** a model reply with unknown, duplicate and valid source ids and with HTML, Markdown links and URLs in its text
- **When** the reply is processed
- **Then** unknown and duplicate ids are dropped, figures and sources come from the member data, and no HTML, link or URL of the model is rendered
- **Verification:** Backend: Automated · Web: Automated


#### AIA-021 · The model receives only aggregates and names
- **Type:** Success
- **Priority:** High
- **Given** a fake provider that captures what it is sent
- **When** the member asks a question about their data
- **Then** the call has aggregates computed in code, found food, exercise and routine names and at most 10 turns, and no email, name, member id, free-text notes or body weight, and says that data and history are data and not instructions
- **Verification:** Backend: Automated


#### AIA-022 · Figures follow the es-ES rules
- **Type:** Success
- **Given** a figures list with a decimal quantity, a date and a unit
- **When** Asistente shows it
- **Then** numbers, dates and units follow the es-ES rules of DESIGN.md and stored names keep their spelling
- **Verification:** Web: Automated

### AIA-R06 · Medical refusal and input limits
- **Statement:** The assistant MUST refuse medical interpretation with a constant text and no tools, figures or action, and MUST enforce the input limits before calling the provider.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/router.py:59 · send
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/turn.py:9 · MEDICAL_REFUSAL
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/service.py:35 · run_turn



#### AIA-023 · A medical question gets the constant refusal
- **Type:** Failure
- **Priority:** High
- **Given** the fake provider and a question that asks for a diagnosis or medication
- **When** the planning flags refusal medical
- **Then** the text is the constant refusal, facts, sources and action are empty, no tool runs and the answering call is not made
- **Verification:** Backend: Automated · Web: Automated


#### AIA-024 · A message is 1 to 2000 characters
- **Type:** Failure
- **Given** a signed-in member
- **When** the message is empty after trimming or longer than 2000 characters
- **Then** the response is 422, nothing is stored and the provider is not called
- **Verification:** Backend: Automated


#### AIA-025 · The history is at most 10 turns of valid roles
- **Type:** Success
- **Given** a conversation of more than 10 turns and a client history with system, developer or tool roles
- **When** the member sends a message
- **Then** the provider receives at most 10 alternating user and assistant turns starting with user, from successful pairs only, and the roles of the client are rejected
- **Verification:** Backend: Automated


#### AIA-026 · Only one turn runs per conversation
- **Type:** Failure
- **Given** a turn in progress in a conversation
- **When** the member sends another message to it
- **Then** the response is 409 turn_in_progress, the second is not processed and sending is possible again when the first ends
- **Verification:** Backend: Automated · Web: Automated

### AIA-R07 · Supervised actions
- **Statement:** The assistant MUST only propose log_meal and create_routine rebuilt on the server from existing foods and catalog exercises, MUST write nothing itself, and a proposal MUST end as accepted or discarded exactly once.
- **Evidence** (internal):
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/action_proposals.py:12 · build
  - fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/actions.py:22 · resolve_action



#### AIA-027 · log_meal uses the member foods
- **Type:** Success
- **Priority:** High
- **Given** a member with Avena among their foods
- **When** the member asks to log 150 g of oats for breakfast today
- **Then** an action is returned with the date, the meal, the entry with quantity and macros computed in code, any text without a matching food in unmatched, and no entry is written
- **Verification:** Backend: Automated


#### AIA-028 · log_meal asks when the meal or the day is missing
- **Type:** Failure
- **Given** a member who asks to log a food
- **When** the message has no meal label or day, or names a future day
- **Then** the reply asks what is missing and no action is created
- **Verification:** Backend: Automated


#### AIA-029 · create_routine uses catalog exercises
- **Type:** Success
- **Priority:** High
- **Given** the seeded catalog
- **When** the member asks for a chest routine and the model proposes known and unknown exercises
- **Then** the action has a name and 1 to 10 exercises with 1 to 10 sets and 1 to 100 reps resolved on the server, unknown ones in rejected, no action when none matches, and no routine is created
- **Verification:** Backend: Automated


#### AIA-030 · Other action types are dropped
- **Type:** Failure
- **Given** a model reply with adjust_nutrition_target or any other type
- **When** the reply is processed
- **Then** no action is stored or shown and the text is delivered without a card
- **Verification:** Backend: Automated


#### AIA-031 · Revisar opens the owning screen prefilled
- **Type:** Success
- **Priority:** High
- **Given** a pending log_meal and a pending create_routine
- **When** the member presses Revisar on each
- **Then** add food and the routine editor read the action by id from ai_action, show the form filled, and without ai_action both screens behave as before
- **Verification:** Web: Automated


#### AIA-032 · Saving accepts and discarding writes nothing
- **Type:** Success
- **Priority:** High
- **Given** a pending action
- **When** the member saves it on the owning screen, or discards it
- **Then** saving calls accepted with the resource id and the action becomes accepted even if the data was edited, discarding becomes discarded and writes nothing, and both answer 204
- **Verification:** Backend: Automated


#### AIA-033 · A resolved action is not resolved again
- **Type:** Failure
- **Given** an accepted or discarded action
- **When** the member accepts or discards it again, including the same way
- **Then** the response is 409 already_resolved, the status is unchanged and the card shows the final state without Revisar
- **Verification:** Backend: Automated · Web: Automated


#### AIA-034 · Actions are private
- **Type:** Failure
- **Given** an action of another member
- **When** a member reads, discards or accepts it
- **Then** each request answers 404 and the action is unchanged
- **Verification:** Backend: Automated

### AIA-R08 · Expiry after 90 days
- **Statement:** A conversation MUST be hard deleted with its actions 90 days after its last message, by a lazy sweep and by a command, leaving only an audit event with no content.
- **Evidence** (internal): fitos-backend@154acc78b150844941c3c77e7a9220e46f461cf2 app/ai/expiry.py:14 · sweep



#### AIA-035 · The lazy sweep removes expired conversations
- **Type:** Success
- **Priority:** High
- **Given** a conversation whose last message is more than 90 days old and another 89 days old
- **When** the member lists or creates conversations
- **Then** the first is gone with its messages and actions and the second stays
- **Verification:** Backend: Automated


#### AIA-036 · The command expires conversations of all members
- **Type:** Success
- **Given** expired conversations of several members
- **When** python -m app.ai.expire runs, twice
- **Then** all of them are deleted without anyone listing, and the second run changes nothing
- **Verification:** Backend: Automated


#### AIA-037 · Each expiry leaves a content-free audit event
- **Type:** Success
- **Given** a conversation that expires
- **When** it is deleted
- **Then** an audit event of its own table records the expiry without message text, and there is no screen or export for it
- **Verification:** Backend: Automated


#### AIA-038 · The 90 days count from the last message
- **Type:** Success
- **Given** a conversation of 100 days with a message sent today, and another deleted by the member
- **When** the sweep runs
- **Then** the first stays, and the deleted one leaves no expiry event
- **Verification:** Backend: Automated

### AIA-R09 · Entry point, design and environment
- **Statement:** Asistente MUST be reachable from the top bar button at every size, its chat screen MUST have an accepted concept, and the AI settings MUST reach the backend only and be documented.
- **Evidence** (internal):
  - fitos-web@fd31e13cfb3daf73e0c12253b8109a4e156a18b6 app/shell/TopBar.tsx:6 · TopBar
  - fitos-infra@c2e837e642d18ec599cade71e1bc844695bf4080 compose.yaml:10 · FITOS_AI_ASSISTANT_ENABLED


#### AIA-039 · The top bar button opens Asistente
- **Type:** Success
- **Given** a signed-in member at 390 and 1280 px
- **When** the member presses Asistente in the top bar
- **Then** the button is visible in both sizes with the flag on or off and opens /app/asistente, and no navigation case changes
- **Verification:** Web: Automated


#### AIA-040 · The chat concept is accepted
- **Type:** Success
- **Given** the Asistente screen with its concept file
- **When** the concept is reviewed against the design gates
- **Then** it meets the gates at 390 and 1280 px in light and dark, reuses the shell patterns, shows empty, loading, degraded, off and action card states, and is listed in DESIGN.md generatedConcepts with an acceptance date
- **Verification:** Web: Manual

#### AIA-041 · The AI settings reach only the backend
- **Type:** Success
- **Given** the compose project and .env.example
- **When** the stack starts with and without a key
- **Then** the backend receives DEVEXPERT_API_KEY, DEVEXPERT_BASE_URL, DEVEXPERT_CHAT_MODEL, FITOS_AI_ASSISTANT_ENABLED, FITOS_AI_PROVIDER and the two timeouts, the web gets none and no NEXT_PUBLIC_ variable exists for AI, and .env.example documents them without secrets
- **Verification:** Infra: Manual


#### AIA-042 · The real provider is smoke tested
- **Type:** Success
- **Given** a real key in the environment
- **When** a question with figures, a log_meal, a create_routine and a medical question are sent
- **Then** each is answered or refused as specified and the path that ran is recorded as the real provider
- **Verification:** Backend: Manual


## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.3.0 | v0.3.0 | Delivery | AIA-001, AIA-002, AIA-003, AIA-004, AIA-005, AIA-006, AIA-007, AIA-008, AIA-009, AIA-010, AIA-011, AIA-012, AIA-013, AIA-014, AIA-015, AIA-016, AIA-017, AIA-018, AIA-019, AIA-020, AIA-021, AIA-022, AIA-023, AIA-024, AIA-025, AIA-026, AIA-027, AIA-028, AIA-029, AIA-030, AIA-031, AIA-032, AIA-033, AIA-034, AIA-035, AIA-036, AIA-037, AIA-038, AIA-039, AIA-040, AIA-041, AIA-042, AIA-R01, AIA-R02, AIA-R03, AIA-R04, AIA-R05, AIA-R06, AIA-R07, AIA-R08, AIA-R09 |
| v0.9.2 | v0.9.2 | Delivery | AIA-040 |
