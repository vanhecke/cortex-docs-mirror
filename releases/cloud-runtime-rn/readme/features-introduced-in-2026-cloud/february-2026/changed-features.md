# Changed Features
Applies to: CLOUD CLOUD-RT
src: cortex-cloud-runtime-security-rn/readme/features-introduced-in-2026-cloud/february-2026/changed-features

[shared B0072 B0072]

| FEATURE | DESCRIPTION |
|---|---|
| Broker VM | The Broker VM Pathfinder applet is now deprecated. |
| Marketplace | The following user interface changes have been implemented:

- **Marketplace** is now relocated to: **Settings** > **Configurations** > **Marketplace** - The **Automation &#x26; Feed Integrations** page is now replaced by the **Data Sources &#x26; Integrations** page (**Settings** > **Data Sources &#x26; Integrations**)

|
| Microsoft Office 365 data collector | Collecting security alerts using the **Use Microsoft Graph API v2 (Beta)** option now uses the [v2 GA API endpoint](https://learn.microsoft.com/en-us/graph/api/resources/security-alert?view=graph-rest-1.0).
Microsoft is deprecating the [Legacy Alerts (v1)](https://learn.microsoft.com/en-us/graph/api/resources/security-api-overview?view=graph-rest-1.0&#x26;preserve-view=true#legacy-alerts) API in **April 2026**. To avoid ingestion failure for instances currently using the Legacy **Alerts** (v1) checkbox, switch to the **Use Microsoft Graph API v2 (Beta)** and verify your custom content (correlation rules, parsing rules, and dashboards) to ensure compatibility with Microsoft’s new alerts schema.
|
