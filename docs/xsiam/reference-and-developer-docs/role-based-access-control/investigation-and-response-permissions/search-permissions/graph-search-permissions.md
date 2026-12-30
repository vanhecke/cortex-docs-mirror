# Graph Search permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Investigation and Response permissions > Search permissions > Graph Search permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/search-permissions/graph-search-permissions
Products: cortex-xsiam
Summary: Manage access to Cortex XSIAM's Graph Search for cloud assets and security findings.
Limits access to Graph Search (**Investigation & Response** → **Search** → **XQL Search** → **Graph Search**), which enables visual exploration of cloud asset relationships, configurations, and security findings through an interactive graph interface, such as discovering cloud asset relationships, investigating security findings, and analyzing effective permissions.

> **Note:** ### Notice
>
> **Note:** Graph Search requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

For more information, see [Graph Search](../../../graph-search.md).

- Graph Search: Cannot view the **Graph Search** page, execute graph queries, or view saved queries. — 
- View: Execute graph queries, export, and support all view capabilities, such as viewing recent queries, graph definitions, and runtime events. — 
- View/Edit: SOC Tier-1, 2, and 3 Analysts: Save graph queries for reuse in investigations.
- View/Edit: Threat Hunter: Full graph search for cloud threat hunting.
- View/Edit: Security Engineer: Full graph search for cloud security engineering/IT Admin.

**Required and recommended Permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Query Center | View | Graph Search translates XQL logic into visual nodes. Without search permissions, the graph cannot query the data lake. Required. |
| Query Library | Enabled with checkboxes selected | Strongly recommended to view and save graph queries in the library tab. Without this, the library tab in the Graph Search side panel may not function correctly. |
| Agent Administrations | View | Recommended to populate host-specific metadata (like OS version or isolation status) within the graph nodes. |
| Asset Inventory | View | Graph Search visualizes cloud asset data. Required to view asset data in the graph search. Required. |
| Cases & Issues | View | Strongly recommended to view cases and issues in graph search. |
| Action Center | View/Edit | Recommended so an analyst can right-click a node (process or file) in the graph and take immediate action, such as Terminate Process. |
