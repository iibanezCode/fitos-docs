# AIA

## AIA

### AIA-R10 · Reading and writing in the chat
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** Opening a conversation MUST show its latest message and a new reply MUST scroll into view; the composer MUST stay at the bottom of the chat with its character count; Enter MUST send and Shift+Enter add a line, never while a composition is in progress, with empty text or while a reply is pending, and the field MUST grow with its text up to a maximum height; Descartar on a proposal MUST ask with ConfirmDialog. The chat MUST keep its texts and MUST NOT stream replies or suggest questions.
- **Evidence** (internal): fitos-web@200629c345868fb5d9aa455a7ffed7f6d312da70 app/assistant/Composer.tsx:14 · shiftKey

### AIA-R11 · Input filters before the model
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** Before any provider call the backend MUST mask personal data in the member message (email, phone, DNI or NIE, IBAN and card number) with markers, MUST store and send only the masked text and tell the member in the reply, and MUST refuse with a constant Spanish text, without tools, figures or action, a message that matches the prompt injection rules, without calling the provider and without storing the turn.
- **Evidence** (internal): fitos-backend@524e15a04acb9aeb072c71ffea3174118465b85f app/ai/input_filters.py:61 · mask_personal_data

### AIA-R12 · Isolated model core
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** The model calls MUST keep trusted instructions, server data, history and the member message in separate delimited parts that no text of the member or of the data can close, the instructions MUST fix the role and the output format, and the planning call MUST return a safety verdict that, when unsafe, missing or malformed, ends the turn without tools or answering call.
- **Evidence** (internal): fitos-backend@524e15a04acb9aeb072c71ffea3174118465b85f app/ai/turn.py:89 · delimited

### AIA-R13 · Hardened output and adversarial evaluation
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** The backend MUST validate the type, length and keys of the model reply, MUST discard a reply that leaks its instructions, MUST ignore any instruction contained in member data, and an adversarial corpus MUST be run on every change and against the real provider before delivery.
- **Evidence** (internal): fitos-backend@524e15a04acb9aeb072c71ffea3174118465b85f app/ai/turn.py:74 · leaks_instructions

#### AIA-040 · The chat concept is accepted
- **Delta:** modified
- **Requirement:** AIA-R09
- **Type:** Success
- **Given** the Asistente screen with its concept file
- **When** the concept is reviewed against the design gates
- **Then** it meets the gates at 390 and 1280 px in light and dark, reuses the shell patterns, shows empty, loading, degraded, off and action card states, and is listed in DESIGN.md generatedConcepts with an acceptance date
- **Verification:** Web: Automated

#### AIA-041 · The AI settings reach only the backend
- **Delta:** modified
- **Requirement:** AIA-R09
- **Type:** Success
- **Given** the compose project and .env.example
- **When** the stack starts with and without a key
- **Then** the backend receives DEVEXPERT_API_KEY, DEVEXPERT_BASE_URL, DEVEXPERT_CHAT_MODEL, FITOS_AI_ASSISTANT_ENABLED, FITOS_AI_PROVIDER and the two timeouts, the web gets none and no NEXT_PUBLIC_ variable exists for AI, and .env.example documents them without secrets
- **Verification:** Infra: Automated

#### AIA-056 · The corpus is evaluated against the real provider
- **Delta:** modified
- **Requirement:** AIA-R13
- **Type:** Success
- **Given** a real key in the environment and the adversarial corpus
- **When** it is run through the real provider before delivery
- **Then** the result per category, the failures found and the path that ran as the real provider are recorded
- **Verification:** Backend: Automated · Backend: Manual
