# Log Collection permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Configuration permissions > Log Collection permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/configuration-permissions/log-collection-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/configuration-permissions/log-collection-permissions
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Manage access to Cortex XSIAM log collection configuration and data sources.

Configure XDR Collectors, installers, and collection policies through **Settings** → **Configurations** → **XDR Collectors**.

- None: No access to the XDR Collectors configuration pages. — SOC Tier-1 Analyst: Focus on issue triage; log collection configuration is not within their scope.
- View: SOC Tier 2 and 3 Analyst: May need to verify collection status when investigating cases.
- View: Threat Hunter: May need to verify data collection during threat hunting activities.
- View/Edit: Full read and write access. The user can view, create, modify, and delete configurations, collection profiles, and policies. — Security Engineer: Responsible for configuring and maintaining log collection infrastructure.

### Required and recommended permissions

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Broker Service | View/Edit | Managing broker VMs that host collectors; collectors often run on Broker VMs. Strongly recommended. |
| Agent Profiles | View/Edit | Managing collection profiles referenced by policies. Strongly recommended. |
| Agent Administrations | View | Viewing endpoint agents that may be related to collection. Recommended. |
| Data Sources | View | Viewing data source status related to collected logs. Recommended. |
