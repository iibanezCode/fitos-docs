# SYS — System availability

> **Platforms:** Backend · Web

## 1. Purpose

Expose current FitOS service availability.

## 4. Functional requirements

### SYS-R01 · Backend health
- **Statement:** The public health endpoint MUST report which service responded and its availability status.
- **Evidence** (internal):
  - fitos-backend@b8f6181ef00d6f16455bdb709e288e92906e9efa app/main.py:21 · health

#### SYS-001 · Backend reports available
- **Type:** Success
- **Priority:** High
- **Given** a client can call the FastAPI application
- **When** a caller requests GET /api/health
- **Then** the backend responds with HTTP 200 and reports service fitos-backend and status ok
- **Verification:** Backend: Automated

### SYS-R02 · OpenAPI document
- **Statement:** The backend MUST describe GET /api/health in its OpenAPI document.
- **Evidence** (internal): fitos-backend@b8f6181ef00d6f16455bdb709e288e92906e9efa app/main.py:12 · app

#### SYS-002 · Health route in OpenAPI
- **Type:** Success
- **Given** a client can call the FastAPI application
- **When** a caller requests GET /api/openapi.json
- **Then** the response describes a GET operation at /api/health
- **Verification:** Backend: Automated

### SYS-R03 · Connected web status
- **Statement:** The FitOS home page MUST display the Spanish connected status when the configured backend returns the expected health document.
- **Evidence** (internal):
  - fitos-web@5a40c983eb7cf91008df1edc1871656ae1683b88 app/page.tsx:28 · Home

#### SYS-003 · Web reports the connected status
- **Type:** Success
- **Priority:** High
- **Given** the web app points to a backend reporting the expected healthy response
- **When** a visitor requests the FitOS home page
- **Then** the page displays «API conectada»
- **Verification:** Web: Manual
- **Verification points** (internal):
  - Web: In the available environment, the home page displays «API conectada»

#### SYS-004 · Web reports unavailable status
- **Type:** Failure
- **Given** the web app cannot obtain the expected healthy response from its configured backend
- **When** a visitor requests the FitOS home page
- **Then** the page displays «API no disponible»
- **Verification:** Web: Manual
- **Verification points** (internal):
  - Web: With the configured backend unavailable, the home page displays «API no disponible»

### SYS-R04 · Web suite reliability
- **Statement:** The web test suite MUST run on the Node major version that fitos-web requires and MUST pass repeatedly with the same code, without intermittent failures; tests that check styles or markup MUST read parsed rules and properties through one shared helper and MUST NOT depend on how the CSS or the markup is formatted.
- **Evidence** (internal): fitos-web@7bd82e73bd49fe25e8aab4d21a616444ae587e33 package.json:6 · engines.node

#### SYS-005 · The web suite is stable on the required Node version
- **Type:** Success
- **Given** fitos-web requires Node 24 or later and its suite once failed intermittently on Node 22
- **When** the suite runs repeatedly on Node 24
- **Then** the draft sheet focus test and the session logger retry test pass on every run and a guard test fails when the Node major is below the required one
- **Verification:** Web: Automated · Web: Manual




#### SYS-010 · Style tests read rules, not formatting
- **Type:** Success
- **Priority:** High
- **Given** the shared style helper and a stylesheet written once minified and once with one declaration per line
- **When** the helper reads both and the eighteen style and markup tests run
- **Then** the helper returns the same rules, properties and token references for both, and the eighteen tests assert through it with no regular expression on CSS or TSX text
- **Verification:** Web: Automated

### SYS-R05 · Allowed origins and demo reset documented
- **Statement:** Compose MUST pass FITOS_ALLOWED_ORIGINS to the backend with http://localhost:8080 and http://127.0.0.1:8080 as default, .env.example and the fitos-infra README MUST document it for the login over HTTPS from another device, and the README MUST say to run seed-demo.sh --reset before each manual delivery check.
- **Evidence** (internal):
  - fitos-infra@84d110ee8cba832751df461fbda02203daa40cd3 compose.yaml:10 · backend.environment.FITOS_ALLOWED_ORIGINS
  - fitos-infra@84d110ee8cba832751df461fbda02203daa40cd3 .env.example:32 · FITOS_ALLOWED_ORIGINS
  - fitos-infra@84d110ee8cba832751df461fbda02203daa40cd3 README.md:117


#### SYS-006 · The allowed origins are configurable
- **Type:** Success
- **Given** the compose project, `.env.example` and the fitos-infra README
- **When** the stack starts with and without FITOS_ALLOWED_ORIGINS and a phone logs in over HTTPS
- **Then** the backend receives the variable with the two local origins as default, the login over the HTTPS origin works when it is listed and the README and `.env.example` explain it
- **Verification:** Infra: Manual


#### SYS-007 · The demo reset is documented before a delivery
- **Type:** Success
- **Given** the fitos-infra README and a stack with demo data dirtied by manual tests
- **When** the person follows the README to reset the demo before a delivery check
- **Then** the README names seed-demo.sh --reset as a step before each manual delivery check and the reset leaves the demo member with the seeded data only
- **Verification:** Infra: Manual


### SYS-R06 · Proxy error page
- **Statement:** When the web does not answer, Caddy MUST answer 502 or 503 with a static Spanish page that has inline styles only, no external fonts, scripts or images, follows the system color scheme and offers to try again; the API routes MUST keep their own errors, and / MUST keep answering 200 so that the frontend healthcheck passes.


#### SYS-008 · Caddy serves the static page for 502 and 503
- **Type:** Success
- **Given** the Caddyfile and the error page in fitos-infra
- **When** the infra test reads them
- **Then** handle_errors serves the page for 502 and 503 outside /api, the page is Spanish with inline styles and no external resource, and the compose file mounts it in the Caddy container
- **Verification:** Infra: Automated


#### SYS-009 · A stopped web shows the error page
- **Type:** Success
- **Priority:** High
- **Given** the stack running from the candidates
- **When** the person requests / and /app, stops the frontend container, requests them and /api/health again, and starts it
- **Then** / answers 200 with the frontend running and the frontend is healthy, with it stopped both answer 502 with «FitOS no responde ahora mismo» in the system scheme while /api/health keeps answering, and after starting it everything answers as before
- **Verification:** Infra: Manual

## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.2.0 | v0.2.0 | Delivery | SYS-005, SYS-R04 |
| v0.9.1 | v0.9.1 | Delivery | SYS-006, SYS-007, SYS-R05 |
| v0.10.0 | v0.10.0 | Delivery | SYS-008, SYS-009, SYS-010, SYS-R04, SYS-R06 |
