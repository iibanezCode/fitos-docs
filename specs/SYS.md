# SYS — System availability

> **Platforms:** Backend · Infra · Web

## 1. Purpose

Expose current FitOS service availability.

## 4. Functional requirements

### SYS-R01 · Backend health
- **Statement:** The public health endpoint MUST report which service responded and its availability status.
- **Evidence** (internal):
  - fitos-backend@b8f6181ef00d6f16455bdb709e288e92906e9efa app/main.py:21 · health
  - fitos-infra@3dbb839c6f49f494180b4a89823bf5502ce852ba infra/Caddyfile:5 · reverse_proxy

#### SYS-001 · Backend reports available
- **Type:** Success
- **Priority:** High
- **Given** a client can call the FastAPI application
- **When** a caller requests GET /api/health
- **Then** the backend responds with HTTP 200 and reports service fitos-backend and status ok
- **Verification:** Backend: Automated · Infra: Manual
- **Verification points** (internal):
  - Infra: In the available environment, GET /api/health through Caddy returns HTTP 200 with the expected JSON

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
  - fitos-infra@3dbb839c6f49f494180b4a89823bf5502ce852ba infra/Caddyfile:9 · reverse_proxy

#### SYS-003 · Web reports the connected status
- **Type:** Success
- **Priority:** High
- **Given** the web app points to a backend reporting the expected healthy response
- **When** a visitor requests the FitOS home page
- **Then** the page displays «API conectada»
- **Verification:** Web: Manual
- **Verification points** (internal):
  - Web: In the available environment, the home route through Caddy displays «API conectada»
