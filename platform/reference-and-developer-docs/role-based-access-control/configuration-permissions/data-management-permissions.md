# Data Management permissions
> Manage access to Cortex data transformation rules and ingestion pipelines.
Applies to: XSIAM XDR
Other versions: AGENTIX `../../../configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/configuration-permissions/data-management-permissions.md`
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/configuration-permissions/data-management-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/configuration-permissions/data-management-permissions

Controls access to dataset configuration, data transformation rules, and data lifecycle management in Cortex through **Settings** → **Configurations** → **Data Management**.

This permission includes:

* Parsing Rules: For data transformation during ingestion
* Data Model Rules: For data normalization
* Event Forwarding: For sending data to external systems

[only XSIAM]

**Note:**
**Note**

Access to view and manage individual datasets is managed separately via the **Dataset Management** permission.

[/only]

[only XDR]

**Note:**
Access to view and manage individual datasets is managed separately via the **Dataset Management** permission.

[/only]

This permission only offers None or View/Edit access. While SOC Tier-2, Tier-3, and Threat Hunters may need to view data schemas for advanced investigations, granting them View/Edit access gives them full control to alter parsing rules, modify datasets, and change ingestion pipelines. Grant this permission with caution and ensure proper change management protocols are in place.

| Permission | Description | Roles Example |
|---|---|---|
| None | Users cannot access Parsing Rules, Data Model Rules, or Event Forwarding pages. | SOC Tier-1 Analyst: Data management configuration is outside Tier-1 responsibilities. |
| View/Edit | Full control over modifying parsing rules, and configuring advanced ingestion pipelines. |

- SOC Tier-2 and 3 Analysts: May need to understand data schemas during investigations/advanced analysis.

- Threat Hunter: May need to understand data schemas and transformations for hunting.

- Security Engineer: Primary responsibility for configuring data pipelines and transformations.

|

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Permissions |
|---|---|---|
| Public APIs | View/Edit | Compute Unit Usage page access; without this, the Compute Unit Usage page is inaccessible. Required. |
| Forensics | View/Edit | Data Export functionality; without this, the Data Export page is inaccessible. Required. |
| Agent Profiles | View/Edit | Some dataset operations reference profiles; needed for full context. Strongly recommended. |
| Dataset Management | Enabled | Required to view and manage the underlying datasets that these rules act upon. |
| Query Center | View/Edit | Running XQL queries against managed datasets. Strongly recommended. |
| Data Sources | View/Edit | Understanding which data sources feed into managed datasets. Recommended. |
