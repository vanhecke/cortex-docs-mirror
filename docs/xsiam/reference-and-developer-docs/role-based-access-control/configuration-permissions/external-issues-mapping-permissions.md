# External Issues Mapping permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Configuration permissions > External Issues Mapping permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/configuration-permissions/external-issues-mapping-permissions
Products: cortex-xsiam
Summary: Manage access to Cortex XSIAM mappings for external issue integrations.
Configure how alerts from third-party systems are translated into Cases through **Settings** → **Configurations** → **Data Collection** → **External Issues Mapping**.

For more information, see [External alerts using External Issue Mapping](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/external-alerts-using-external-issue-mapping.md).

- None: Users cannot access the **External Issue Mapping** page. — SOC Tier-1 Analyst: External mapping configuration is not within Tier-1 scope.
- View: SOC Tier 2 and 3 Analysts: Can review mappings for investigation purposes.
- View: Threat Hunter: Understanding issue sources is valuable for threat hunting.
- View/Edit: Users have full control over external issue mapping configurations. They can create new parsers and mapping rules, modify existing field mappings and transformation logic, enable or disable specific mappings, configure how external issue fields map to issue properties, and delete mapping configurations. — Security Engineer: Responsible for configuring alert mappings and parsers.

### Required and recommended permissions

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Cases & Issues | View | View the issues that result from external mappings. Required. |
| Detection Rules | View | Understanding correlation rules that may use external issues. Strongly Recommended. |
| Data Sources | View | Understanding which data sources feed into external issue mappings. Recommended. |
