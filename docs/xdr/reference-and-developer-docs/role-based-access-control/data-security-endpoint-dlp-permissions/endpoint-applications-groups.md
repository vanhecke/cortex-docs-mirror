# Endpoint Applications Groups

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Data Security - Endpoint DLP permissions > Endpoint Applications Groups
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/data-security-endpoint-dlp-permissions/endpoint-applications-groups
Products: cortex-xdr
Summary: Configure permissions for endpoint application groups.
Endpoint Applications Groups allow organizing endpoint applications into logical groups for use in Data-in-motion Rules. Instead of selecting individual applications in a rule, administrators can reference an application group, making rule management more scalable. Groups can contain custom application groups (user-defined collections of applications) and catalog web application groups (predefined web application categories).

Users access Endpoint Applications by going to **Modules** → **Data Security** → **Endpoint Data-in-Motion Rules** → **Endpoint Applications Groups**.

For more information, see Create endpoint application groups.

- None: SOC Tier-1 Analyst: Application group management is outside Tier-1 scope.
- None: Application group management is outside the IT infrastructure administration scope.
- View: SOC Tier-2 and 3 Analysts: May need to review group definitions when investigating DLP issues/advanced analysis.
- View: Threat Hunter: May need to understand application groupings for threat hunting context.
- View/Edit: Security Engineer: Responsible for organizing applications into groups for DLP rule management.
- View/Edit: Security Admin: Full administrative access to all DLP configurations.

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Endpoint Applications | View | Strongly recommended. Applications are organized into groups; viewing groups is essential to understanding how applications are categorized and used in rules. |
