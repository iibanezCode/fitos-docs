# ACC — Onboarding and settings

## ACC

#### ACC-014 · Weights and volumes use the decimal comma
- **Delta:** modified
- **Requirement:** ACC-R05
- **Reason:** Carried unchanged so the web task that unifies the weight formatter is bound to it and its test is rerun.
- **Type:** Success
- **Priority:** High
- **Given** weights of 83.8 kg and 80 kg, volumes of 5837 kg, 16716 kg and 29961.3 kg, and the same figures for a member who shows lb
- **When** the shared formatter renders them
- **Then** in kg they read «83,8 kg», «80 kg», «5837 kg», «16.716 kg» and «29.961,3 kg», in lb they keep at most one decimal with a comma, and none contains a decimal point
- **Verification:** Web: Automated

#### ACC-015 · Every screen shows the Spanish format
- **Delta:** modified
- **Requirement:** ACC-R05
- **Reason:** Carried unchanged so the web task that unifies the weight formatter is bound to it and the manual check is rerun.
- **Type:** Success
- **Given** a member with sessions, records, an exercise progression and a weekly volume whose figures have decimals or five digits
- **When** the member opens Entreno, Progreso with the Entreno segment, a session detail, the history and Hoy
- **Then** the records, the chart summaries and axes, the tables, the week summary, the session detail, the history and the Hoy tiles show weights and volumes with the decimal comma and, from five digits, the dot as thousands separator, and none shows a decimal point
- **Verification:** Web: Manual
