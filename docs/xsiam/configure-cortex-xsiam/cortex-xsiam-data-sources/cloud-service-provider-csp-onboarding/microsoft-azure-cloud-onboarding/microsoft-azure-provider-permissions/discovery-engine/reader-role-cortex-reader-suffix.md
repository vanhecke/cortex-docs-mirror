# Reader Role (cortex-reader-{suffix})

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Discovery Engine permissions > Reader Role (cortex-reader-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the Reader Role (cortex-reader-{suffix}) in the Discovery Engine capability.

This custom Azure RBAC role grants read-only access to Azure resource metadata via the `*/read` action. No resource is ever created, modified, or deleted.

|  |  |
| --- | --- |
| Created when | All onboarding scopes. |
| Assigned to | Cortex XSIAM Service Principal. |
| Assignment scope | Matches the onboarded scope. |
| Used by | Cortex XSIAM asset discovery to read metadata across the Azure resource types Cortex XSIAM scans. |

**`cortex-reader-{suffix}` permissions:**

| Permission | Description |
| --- | --- |
| \*/read | Provide read-only access to get metadata of all managed data assets. Cortex XSIAM uses this broad read permission to inventory and assess the security posture of all Azure resources without making any modifications. |
