# Threat Intelligence permission - API configuration

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Configuration permissions > Threat Intelligence permission - API configuration
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/configuration-permissions/threat-intelligence-permission-api-configuration
Products: cortex-agentix
Summary: Control access to Cortex AgentiX external threat intelligence API configuration.
Controls access to the configuration page for external threat intelligence API keys (Virus Total) on **Settings** → **Configurations** → **Integrations** → **Threat Intelligence**. This configuration enables the enrichment of indicators within the tenant using Virus Total.

- None: The user cannot access or view the **Threat Intelligence** configuration page. — SOC Tier-1 Analyst: Uses TI data but doesn't configure.
- View: Users can see if a VirusTotal API key is configured but cannot add, edit, or test the key. — SOC Tier-2 and 3 Analysts: May need to review TI configurations.
- View/Edit: Threat Hunter: Configure and use TI feeds
- View/Edit: Security Engineer: Configure TI feed integrations.

**Required and recommended permissions**

Managing threat intelligence effectively requires access to the modules that consume this data. Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Threat Intelligence | View/Edit | Strongly recommended to access the Threat Intel module to manage indicators and IOCs that consume TI data. |
| Detection Rules | View/Edit | Strongly recommended to manage IOC and BIOC detection rules that leverage threat intelligence feeds. |
| Integrations | View | Recommended to view integration instances that ingest threat intelligence data. |
| Credentials | View | Recommended to view credentials used by TI feed integrations. |
| Query Center | View | Recommended to query threat intelligence data via XQL for hunting and analysis. |
