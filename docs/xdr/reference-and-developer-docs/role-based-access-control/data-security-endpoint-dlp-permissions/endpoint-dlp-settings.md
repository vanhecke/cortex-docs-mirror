# Endpoint DLP Settings

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Data Security - Endpoint DLP permissions > Endpoint DLP Settings
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/data-security-endpoint-dlp-permissions/endpoint-dlp-settings
Products: cortex-xdr
Summary: Configure permissions for Endpoint DLP settings.
Endpoint DLP Settings provide global options that dictate the overarching behavior of the Data Loss Prevention (DLP) engine across all endpoints.

Users access Endpoint DLP Settings by going to **Modules** → **Data Security** → **Endpoint Data-in-Motion Rules** → **Endpoint DLP Settings**.

> **Warning:** ### Caution
>
> **Warning:** Modifications made on this page, such as changing the default action (allow/block file movement), adjusting rule suppression thresholds, or altering browser extension installation modes, will globally affect all Data-in-Motion Rules and overall DLP enforcement. Proceed with caution when adjusting thresholds.

For more information, see Configure endpoint DLP settings.

- None: SOC Tier-1 Analyst: DLP settings are outside Tier-1 scope.
- None: DLP engine settings management is outside the IT infrastructure administration scope.
- View: SOC Tier-2 and 3 Analysts: May need to review DLP settings when troubleshooting DLP-related cases/advanced analysis.
- View: Threat Hunter: DLP settings are not typically relevant to threat hunting activities.
- View/Edit: Security Engineer: Responsible for configuring and tuning DLP settings.
- View/Edit: Security Admin: Full administrative access to all DLP configurations.

**Required and recommended permissions**

Endpoint DLP Settings act as the global baseline for the DLP engine. To safely modify these settings, administrators need visibility into the specific rules that enforce the data security posture and the agents that deploy them.

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Data-in-Motion Rules | View | Strongly recommended. Global DLP settings (like default actions and browser extensions) directly dictate how Data-in-Motion rules operate. Understanding the currently active rules provides critical context before making global changes. |
| Agent Administrations | View | Strongly recommended. Recommended. DLP settings and browser extensions are deployed via the endpoint agent. Viewing agent statuses helps administrators verify that global DLP configurations are being successfully deployed. |
| Data Classification | View | Recommended. Endpoint DLP Settings are closely related to the tenant's broader Data Classification configurations, which define what the DLP engine considers sensitive data. |
