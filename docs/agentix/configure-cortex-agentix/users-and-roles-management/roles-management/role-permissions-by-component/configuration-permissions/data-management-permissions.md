# Data Management permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Configuration permissions > Data Management permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/configuration-permissions/data-management-permissions
Products: cortex-agentix
Summary: Control access to Cortex AgentiX dataset configuration and data lifecycle management.
Controls access to dataset configuration, data transformation rules, and data lifecycle management in Cortex AgentiX through **Settings** → **Configurations** → **Data Management**. This permission includes:

* Event Forwarding: For sending data to external systems

> **Warning:** ### Caution
>
> **Warning:** This permission only offers None or View/Edit access. While SOC Tier-2, Tier-3, and Threat Hunters may need to view data schemas for advanced investigations, granting them View/Edit access gives them full control to modify datasets, and change ingestion pipelines. Grant this permission with caution and ensure proper change management protocols are in place.

- None: Users cannot access Event Forwarding pages. — SOC Tier-1 Analyst: Data management configuration is outside Tier-1 responsibilities.
- View/Edit: SOC Tier-2 and 3 Analysts: May need to understand data schemas during investigations/advanced analysis.
- View/Edit: Threat Hunter: May need to understand data schemas and transformations for hunting.
- View/Edit: Security Engineer: Primary responsibility for configuring data pipelines and transformations.

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Permissions |
| --- | --- | --- |
| Public APIs | View/Edit | Compute Unit Usage page access; without this, the Compute Unit Usage page is inaccessible. Required. |
| Dataset Management | Enabled | Required to view and manage the underlying datasets that these rules act upon. |
| Query Center | View/Edit | Running XQL queries against managed datasets. Strongly recommended. |
| Data Sources | View/Edit | Understanding which data sources feed into managed datasets. Recommended. |
