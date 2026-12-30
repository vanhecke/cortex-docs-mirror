# Discovery Engine permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Discovery Engine permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure Discovery Engine permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

The Discovery Engine permissions (and Base permissions) form the core of Cortex XSIAM's visibility and asset inventory capabilities. These permissions provide the foundational access necessary for continuous asset discovery and Cloud Security Posture Management (CSPM) scanning across your cloud estate.

The following table lists the roles and policies that Cortex XSIAM uses for Discovery Engine:

| Role or policy | Description | Created when |
| --- | --- | --- |
| [Actions Role (cortex-actions-{suffix})](discovery-engine/actions-role-cortex-actions-suffix.md) | Custom Azure RBAC role with the read-like posture-assessment actions Cortex XSIAM needs in addition to plain reads. | All onboarding scopes. |
| [Reader Role (cortex-reader-{suffix})](discovery-engine/reader-role-cortex-reader-suffix.md) | This custom Azure RBAC role grants read-only access to Azure resource metadata via the `*/read` action. | All onboarding scopes. |
| [Microsoft Graph Application (GRAPH_API)](discovery-engine/microsoft-graph-application-graph-api.md) | Microsoft Graph application permissions that Cortex XSIAM uses to read your Microsoft Entra ID directory for cloud infrastructure entitlement management (CIEM) and Entra ID posture assessment. | Tenant scope and Entra ID-only onboarding. Management group scope, only with an Azure Resource Manager (ARM) template. |
