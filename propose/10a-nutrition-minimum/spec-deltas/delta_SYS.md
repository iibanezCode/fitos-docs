# SYS — System availability

## SYS

### SYS-R04 · Web suite reliability
- **Delta:** new
- **Statement:** The web test suite MUST run on the Node major version that fitos-web requires and MUST pass repeatedly with the same code, without intermittent failures.

#### SYS-005 · The web suite is stable on the required Node version
- **Delta:** new
- **Type:** Success
- **Given** fitos-web requires Node 24 or later and its suite once failed intermittently on Node 22
- **When** the suite runs repeatedly on Node 24
- **Then** the draft sheet focus test and the session logger retry test pass on every run and a guard test fails when the Node major is below the required one
- **Verification:** Web: Automated · Web: Manual
