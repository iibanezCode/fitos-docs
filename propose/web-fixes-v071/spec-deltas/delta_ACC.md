# ACC — Onboarding and settings

## ACC

### ACC-R05 · Spanish number format for weights and volumes
- **Delta:** new
- **Statement:** Every weight and volume the web shows in kg or lb MUST use the Spanish format, with a comma as the decimal separator, at most one decimal and a dot as the thousands separator from five digits, produced by one shared formatter, so that no screen shows a decimal point.

#### ACC-014 · Weights and volumes use the decimal comma
- **Delta:** new
- **Requirement:** ACC-R05
- **Type:** Success
- **Priority:** High
- **Given** weights of 83.8 kg and 80 kg, volumes of 5837 kg, 16716 kg and 29961.3 kg, and the same figures for a member who shows lb
- **When** the shared formatter renders them
- **Then** in kg they read «83,8 kg», «80 kg», «5837 kg», «16.716 kg» and «29.961,3 kg», in lb they keep at most one decimal with a comma, and none contains a decimal point
- **Verification:** Web: Automated

#### ACC-015 · Every screen shows the Spanish format
- **Delta:** new
- **Requirement:** ACC-R05
- **Type:** Success
- **Given** a member with sessions, records, an exercise progression and a weekly volume whose figures have decimals or five digits
- **When** the member opens Entreno, Progreso with the Entreno segment, a session detail, the history and Hoy
- **Then** the records, the chart summaries and axes, the tables, the week summary, the session detail, the history and the Hoy tiles show weights and volumes with the decimal comma and, from five digits, the dot as thousands separator, and none shows a decimal point
- **Verification:** Web: Manual
