# Changed Features

Path: Cortex AgentiX Release Information > Features Introduced in This Release > November 2026 > Changed Features
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix-rn/features-introduced-in-this-release/november-2026/changed-features
Products: cortex-agentix
These features have been modified or removed in this release.

| FEATURE | DESCRIPTION |
| --- | --- |
| API keys | Previously, all users with Public API permissions could see and delete any custom API key in the tenant. Now, non-administrator users can only view and manage the keys they created, and these keys inherit the last editor's access permissions and scope. |
| API key audit logging | Identify exactly which API key performed a logged action. Audit logs now list the API key itself, instead of showing "N/A" or the name of the user who created the key. |
| Object access defaults | Cortex AgentiX now enables all granular access settings for objects by default for new tenants (located under **Settings** > **Configurations** > **Access Management**). Existing tenants remain unchanged. |
| Datasets | Previously, any user capable of running XQL queries could create or append data to any existing user managed dataset (User, Lookup, Dataset Views, and Correlation datasets) dataset. To prevent unauthorized modifications, user managed datasets now support granular, dataset-level permissions (Create, Viewer, and Editor). |
| Unified connector sub-capabilities | The workflow for duplicating custom integration content has changed for tenants onboarded after July 26, 2026, and for specific vendors transitioned to the unified connector experience. For sub-capabilities (integrations) within a unified connector, the **Data Sources & Integrations** page no longer offers duplication or source-code viewing - view the source code in GitHub and use the `demisto-sdk` instead. Integrations not yet transitioned keep the **Duplicate** and **View Source** options. |
| Unified Okta connector | Control exactly which Okta identity data you collect. A single Okta connector now covers log collection, asset configuration, security posture, and identity prevention. |
