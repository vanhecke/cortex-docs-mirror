# Public API

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Configuration permissions > Public API
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/configuration-permissions/public-api
Products: cortex-xsiam
Summary: Manage access to Cortex XSIAM public API configuration and credentials.
Controls access to API key management for external integrations. This includes creating, viewing, editing, and revoking API keys that allow external systems to interact with Cortex XSIAM in Settings → Configurations → Integrations → API Keys. The Public API permissions also manage access to the Compute Unit Usage page.

### Error Handling

Any API call attempting to fetch, list, or modify stored secrets using a restricted key will return a 403 Forbidden error with an Insufficient permissions message. This ensures that automated workflows, scripts, and CLI interactions follow a strict least-privilege model.

- None: **Access level**: 403 Forbidden
- None: **Capabilities**: All credential endpoints are blocked. Automated workflows, scripts, and CLI interactions cannot view, list, or reference stored secrets.
- View: SOC Tier-2 and 3 Analysts: May need to verify API integrations.
- View: Threat Hunter: Review API integrations for hunting.
- View/Edit: The user has full control over API keys, including creating, editing, and deleting them. The user can view the Compute Unit Usage page and edit the daily compute unit limit. — Security Engineer: Develop and manage API integrations. Manage daily usage of compute units.

#### Required and recommended permissions

As API keys are often used to bridge data between modules, consider the following dependencies:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Audit | View | Strongly recommended to track API key creation, modification, and deletion events for security compliance. |
| Integrations | View | Recommended to understand which integrations use API keys for data collection. |
| Credentials | View | Recommended to view credentials that may be associated with API-based integrations. |
