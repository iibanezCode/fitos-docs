# SYS

## SYS

### SYS-R06 · Proxy error page
- **Delta:** modified
- **Reason:** Code evidence added; the statement is unchanged.
- **Statement:** When the web does not answer, Caddy MUST answer 502 or 503 with a static Spanish page that has inline styles only, no external fonts, scripts or images, follows the system color scheme and offers to try again; the API routes MUST keep their own errors, and / MUST keep answering 200 so that the frontend healthcheck passes.
- **Evidence** (internal): fitos-infra@55034bd8e12632a43e8d346f3ab4968f8fc3b3e7 infra/Caddyfile:14 · handle_errors

#### SYS-003 · Web reports the connected status
- **Delta:** modified
- **Requirement:** SYS-R03
- **Type:** Success
- **Priority:** High
- **Given** the web app points to a backend reporting the expected healthy response
- **When** a visitor requests the FitOS home page
- **Then** the page displays «API conectada»
- **Verification:** Web: Automated
- **Verification points** (internal):
  - Web: the home page displays «API conectada»

#### SYS-004 · Web reports unavailable status
- **Delta:** modified
- **Requirement:** SYS-R03
- **Type:** Failure
- **Given** the web app cannot obtain the expected healthy response from its configured backend
- **When** a visitor requests the FitOS home page
- **Then** the page displays «API no disponible»
- **Verification:** Web: Automated
- **Verification points** (internal):
  - Web: With the configured backend unavailable, the home page displays «API no disponible»

#### SYS-005 · The web suite is stable on the required Node version
- **Delta:** modified
- **Requirement:** SYS-R04
- **Type:** Success
- **Given** fitos-web requires Node 24 or later and its suite once failed intermittently on Node 22
- **When** the suite runs repeatedly on Node 24
- **Then** the draft sheet focus test and the session logger retry test pass on every run and a guard test fails when the Node major is below the required one
- **Verification:** Web: Automated

#### SYS-006 · The allowed origins are configurable
- **Delta:** modified
- **Requirement:** SYS-R05
- **Type:** Success
- **Given** the compose project, `.env.example` and the fitos-infra README
- **When** the stack starts with and without FITOS_ALLOWED_ORIGINS and a phone logs in over HTTPS
- **Then** the backend receives the variable with the two local origins as default, the login over the HTTPS origin works when it is listed and the README and `.env.example` explain it
- **Verification:** Infra: Automated · Infra: Manual

#### SYS-007 · The demo reset is documented before a delivery
- **Delta:** modified
- **Requirement:** SYS-R05
- **Type:** Success
- **Given** the fitos-infra README and a stack with demo data dirtied by manual tests
- **When** the person follows the README to reset the demo before a delivery check
- **Then** the README names seed-demo.sh --reset as a step before each manual delivery check and the reset leaves the demo member with the seeded data only
- **Verification:** Infra: Automated

#### SYS-009 · A stopped web shows the error page
- **Delta:** modified
- **Requirement:** SYS-R06
- **Type:** Success
- **Priority:** High
- **Given** the stack running from the candidates
- **When** the person requests / and /app, stops the frontend container, requests them and /api/health again, and starts it
- **Then** / answers 200 with the frontend running and the frontend is healthy, with it stopped both answer 502 with «FitOS no responde ahora mismo» in the system scheme while /api/health keeps answering, and after starting it everything answers as before
- **Verification:** Infra: Automated
