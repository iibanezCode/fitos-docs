# SYS — System

## SYS

### SYS-R05 · Allowed origins and demo reset documented
- **Delta:** new
- **Statement:** Compose MUST pass FITOS_ALLOWED_ORIGINS to the backend with http://localhost:8080 and http://127.0.0.1:8080 as default, .env.example and the fitos-infra README MUST document it for the login over HTTPS from another device, and the README MUST say to run seed-demo.sh --reset before each manual delivery check.

#### SYS-006 · The allowed origins are configurable
- **Delta:** new
- **Requirement:** SYS-R05
- **Type:** Success
- **Given** the compose project, `.env.example` and the fitos-infra README
- **When** the stack starts with and without FITOS_ALLOWED_ORIGINS and a phone logs in over HTTPS
- **Then** the backend receives the variable with the two local origins as default, the login over the HTTPS origin works when it is listed and the README and `.env.example` explain it
- **Verification:** Infra: Manual

#### SYS-007 · The demo reset is documented before a delivery
- **Delta:** new
- **Requirement:** SYS-R05
- **Type:** Success
- **Given** the fitos-infra README and a stack with demo data dirtied by manual tests
- **When** the person follows the README to reset the demo before a delivery check
- **Then** the README names seed-demo.sh --reset as a step before each manual delivery check and the reset leaves the demo member with the seeded data only
- **Verification:** Infra: Manual
