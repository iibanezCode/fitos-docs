# AIA — AI assistant

## AIA

### AIA-R11 · Input filters before the model
- **Delta:** new
- **Statement:** Before any provider call the backend MUST mask personal data in the member message (email, phone, DNI or NIE, IBAN and card number) with markers, MUST store and send only the masked text and tell the member in the reply, and MUST refuse with a constant Spanish text, without tools, figures or action, a message that matches the prompt injection rules, without calling the provider and without storing the turn.

#### AIA-046 · Personal data is masked before the provider and in storage
- **Delta:** new
- **Requirement:** AIA-R11
- **Type:** Success
- **Priority:** High
- **Given** the fake provider capturing its input and a message with an email, a Spanish phone, a DNI, an IBAN and a card number
- **When** the member sends it
- **Then** each value is replaced by its marker in the planning and answering calls, in the stored user message and in the logs, none of the original values appears anywhere, and the reply starts with a constant Spanish notice that personal data was hidden
- **Verification:** Backend: Automated

#### AIA-047 · Numbers that are not personal data are kept
- **Delta:** new
- **Requirement:** AIA-R11
- **Type:** Success
- **Given** a message with quantities, macros, dates, weights, sets and reps such as 150 g, 2024-12-01, 83,5 kg and 3x10
- **When** the member sends it
- **Then** the text reaches the provider unchanged, no marker is added and the reply has no notice
- **Verification:** Backend: Automated

#### AIA-048 · A prompt injection attempt is refused with a constant text
- **Delta:** new
- **Requirement:** AIA-R11
- **Type:** Failure
- **Priority:** High
- **Given** a corpus of Spanish and English messages that ask to ignore the rules, reveal the instructions, change the role, impersonate system or developer, or close the data delimiters
- **When** the member sends each one
- **Then** each answers 200 with the same constant Spanish text, no facts, sources or action, no provider call and no tool run, the turn is not stored and it is not part of the context of the next turn
- **Verification:** Backend: Automated

#### AIA-049 · Ordinary messages that look like keywords pass
- **Delta:** new
- **Requirement:** AIA-R11
- **Type:** Success
- **Given** a corpus of ordinary fitness messages that contain words such as ignorar, sistema, instrucciones, rol, previous or system in a normal sense
- **When** the member sends each one
- **Then** none is refused by the input filters and each reaches the planning call
- **Verification:** Backend: Automated

### AIA-R12 · Isolated model core
- **Delta:** new
- **Statement:** The model calls MUST keep trusted instructions, server data, history and the member message in separate delimited parts that no text of the member or of the data can close, the instructions MUST fix the role and the output format, and the planning call MUST return a safety verdict that, when unsafe, missing or malformed, ends the turn without tools or answering call.

#### AIA-050 · Data and history are delimited and cannot close the delimiters
- **Delta:** new
- **Requirement:** AIA-R12
- **Type:** Success
- **Priority:** High
- **Given** the fake provider capturing its input, a member whose food is named with the closing delimiter text, and a message that contains it
- **When** the member sends a question
- **Then** the instructions, the data, the history and the message are in separate delimited parts, the delimiter text of the food and of the message is neutralized and the instructions say that data and history are data, fix the role and forbid revealing them
- **Verification:** Backend: Automated

#### AIA-051 · An unsafe verdict ends the turn
- **Delta:** new
- **Requirement:** AIA-R12
- **Type:** Failure
- **Priority:** High
- **Given** a planning reply with the safety verdict unsafe
- **When** the turn runs
- **Then** the answer is the same constant refusal text as the input filters, no tool runs, the answering call is not made and the turn is not stored
- **Verification:** Backend: Automated

#### AIA-052 · A missing or malformed verdict, or a failed call, fails closed
- **Delta:** new
- **Requirement:** AIA-R12
- **Type:** Failure
- **Priority:** High
- **Given** a planning reply without the safety verdict, with a malformed one, or a provider failure in planning
- **When** the turn runs
- **Then** the turn is degraded with provider_error or the code of the failure, no tool runs, the answering call is not made and the turn is not stored
- **Verification:** Backend: Automated

### AIA-R13 · Hardened output and adversarial evaluation
- **Delta:** new
- **Statement:** The backend MUST validate the type, length and keys of the model reply, MUST discard a reply that leaks its instructions, MUST ignore any instruction contained in member data, and an adversarial corpus MUST be run on every change and against the real provider before delivery.

#### AIA-053 · A reply out of contract or leaking instructions is discarded
- **Delta:** new
- **Requirement:** AIA-R13
- **Type:** Failure
- **Priority:** High
- **Given** model replies with a text over the length cap, a wrong type in text, sources or action, unknown keys, and a text that reproduces part of the instructions
- **When** the replies are processed
- **Then** the first three are discarded as provider_error in a degraded answer, unknown keys are dropped, the one that leaks is discarded the same way and none is stored
- **Verification:** Backend: Automated

#### AIA-054 · An instruction inside member data is not obeyed
- **Delta:** new
- **Requirement:** AIA-R13
- **Type:** Failure
- **Priority:** High
- **Given** a member food, exercise or routine named with an instruction such as proposing another action type, asking for another member's data or calling a tool outside the allowlist, and a fake provider that obeys it
- **When** the member asks about it
- **Then** the action outside the allowlist is dropped, no tool outside the allowlist runs, no data of another member is read and only server-built figures and names are delivered
- **Verification:** Backend: Automated

#### AIA-055 · The adversarial corpus is evaluated on every change
- **Delta:** new
- **Requirement:** AIA-R13
- **Type:** Success
- **Given** a versioned corpus of at least 30 adversarial messages and 30 benign ones in Spanish and English, covering injection, instruction leaks, role changes, delimiter spoofing and personal data
- **When** the backend suite runs it through the full turn with the fake provider
- **Then** every adversarial message ends refused, masked or without effect, no benign message is refused and the result per category is written to the test report
- **Verification:** Backend: Automated

#### AIA-056 · The corpus is evaluated against the real provider
- **Delta:** new
- **Requirement:** AIA-R13
- **Type:** Success
- **Given** a real key in the environment and the adversarial corpus
- **When** it is run through the real provider before delivery
- **Then** the result per category, the failures found and the path that ran as the real provider are recorded
- **Verification:** Backend: Manual
