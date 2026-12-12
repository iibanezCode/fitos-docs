# SYS — System availability

## SYS

### SYS-R06 · Proxy error page
- **Delta:** new
- **Statement:** When the web does not answer, Caddy MUST answer 502 or 503 with a static Spanish page that has inline styles only, no external fonts, scripts or images, follows the system color scheme and offers to try again; the API routes MUST keep their own errors, and / MUST keep answering 200 so that the frontend healthcheck passes.

#### SYS-008 · Caddy serves the static page for 502 and 503
- **Delta:** new
- **Requirement:** SYS-R06
- **Type:** Success
- **Given** the Caddyfile and the error page in fitos-infra
- **When** the infra test reads them
- **Then** handle_errors serves the page for 502 and 503 outside /api, the page is Spanish with inline styles and no external resource, and the compose file mounts it in the Caddy container
- **Verification:** Infra: Automated

#### SYS-009 · A stopped web shows the error page
- **Delta:** new
- **Requirement:** SYS-R06
- **Type:** Success
- **Priority:** High
- **Given** the stack running from the candidates
- **When** the person requests / and /app, stops the frontend container, requests them and /api/health again, and starts it
- **Then** / answers 200 with the frontend running and the frontend is healthy, with it stopped both answer 502 with «FitOS no responde ahora mismo» in the system scheme while /api/health keeps answering, and after starting it everything answers as before
- **Verification:** Infra: Manual

### SYS-R04 · Web suite reliability
- **Delta:** modified
- **Statement:** The web test suite MUST run on the Node major version that fitos-web requires and MUST pass repeatedly with the same code, without intermittent failures; tests that check styles or markup MUST read parsed rules and properties through one shared helper and MUST NOT depend on how the CSS or the markup is formatted.

#### SYS-010 · Style tests read rules, not formatting
- **Delta:** new
- **Requirement:** SYS-R04
- **Type:** Success
- **Priority:** High
- **Given** the shared style helper and a stylesheet written once minified and once with one declaration per line
- **When** the helper reads both and the eighteen style and markup tests run
- **Then** the helper returns the same rules, properties and token references for both, and the eighteen tests assert through it with no regular expression on CSS or TSX text
- **Verification:** Web: Automated
