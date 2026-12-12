# AIA — AI assistant

## AIA

### AIA-R10 · Reading and writing in the chat
- **Delta:** new
- **Statement:** Opening a conversation MUST show its latest message and a new reply MUST scroll into view; the composer MUST stay at the bottom of the chat with its character count; Enter MUST send and Shift+Enter add a line, never while a composition is in progress, with empty text or while a reply is pending, and the field MUST grow with its text up to a maximum height; Descartar on a proposal MUST ask with ConfirmDialog. The chat MUST keep its texts and MUST NOT stream replies or suggest questions.

#### AIA-043 · The chat opens and stays at the latest message
- **Delta:** new
- **Requirement:** AIA-R10
- **Type:** Success
- **Given** a conversation with thirty messages
- **When** the member opens it and then sends a question that gets a reply
- **Then** the latest message is in view on opening, the reply is scrolled into view when it arrives, and the dots indicator with its hidden text shows while the reply is pending
- **Verification:** Web: Automated

#### AIA-044 · Enter sends and Shift+Enter adds a line
- **Delta:** new
- **Requirement:** AIA-R10
- **Type:** Success
- **Priority:** High
- **Given** the composer
- **When** the member types a question and presses Enter, types two lines with Shift+Enter, presses Enter during an IME composition, presses Enter on an empty field and presses Enter while a reply is pending
- **Then** only the first and the second Enter after the two lines send, the lines are kept, the field grows with them up to its maximum and then scrolls, and the composition, the empty field and the pending reply send nothing
- **Verification:** Web: Automated

#### AIA-045 · Descartar asks with a confirmation dialog
- **Delta:** new
- **Requirement:** AIA-R10
- **Type:** Success
- **Given** a pending proposal card
- **When** the member presses Descartar, cancels, presses it again and confirms
- **Then** a ConfirmDialog asks «¿Descartar esta propuesta?», cancelling keeps the proposal and returns focus to Descartar, confirming discards it, and window.confirm is never called
- **Verification:** Web: Automated
