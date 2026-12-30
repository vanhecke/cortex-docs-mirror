# Changed Features

Path: Cortex XSIAM Release Information > Features introduced in 2026 > February 2026 > Changed Features
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-rn/readme/features-introduced-in-2026-xsiam/february-2026/changed-features
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-6.x-rn/readme/features-introduced-in-2026/february-2026/changed-features
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam

These features have been modified or removed in this release.

- Broker VM: The Broker VM Pathfinder applet is now deprecated.
- Marketplace: **Marketplace** is now relocated to: **Settings** &gt; **Configurations** &gt; **Marketplace**
- The **Automation & Feed Integrations** page is now replaced by the **Data Sources & Integrations** page (**Settings** &gt; **Data Sources & Integrations**)
- Microsoft Office 365 data collector: Collecting security alerts using the **Use Microsoft Graph API v2 (Beta)** option now uses the [v2 GA API endpoint](https://learn.microsoft.com/en-us/graph/api/resources/security-alert?view=graph-rest-1.0).
Microsoft is deprecating the [Legacy Alerts (v1)](https://learn.microsoft.com/en-us/graph/api/resources/security-api-overview?view=graph-rest-1.0&preserve-view=true#legacy-alerts) API in **April 2026**. To avoid ingestion failure for instances currently using the Legacy **Alerts** (v1) checkbox, switch to the **Use Microsoft Graph API v2 (Beta)** and verify your custom content (correlation rules, parsing rules, and dashboards) to ensure compatibility with Microsoft’s new alerts schema.
