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
- **Statement:** The web test suite MUST run on the Node major version that fitos-web requires and MUST pass repeatedly with the same code, without intermittent failures.
- **Evidence** (internal): fitos-web@7bd82e73bd49fe25e8aab4d21a616444ae587e33 package.json:6 · engines.node


#### SYS-005 · The web suite is stable on the required Node version
- **Type:** Success
- **Given** fitos-web requires Node 24 or later and its suite once failed intermittently on Node 22
- **When** the suite runs repeatedly on Node 24
- **Then** the draft sheet focus test and the session logger retry test pass on every run and a guard test fails when the Node major is below the required one
- **Verification:** Web: Automated · Web: Manual


## 11. History

| Date | Source | Change | IDs |
| --- | --- | --- | --- |
| v0.2.0 | v0.2.0 | Delivery | SYS-005, SYS-R04 |
