# Discovery Engine permissions

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Discovery Engine permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine
Products: cortex-cloud-runtime, cortex-cloud
Summary: Review the Microsoft Azure Discovery Engine permissions that Cortex Cloud requests during cloud onboarding, organized by role and policy.
The Discovery Engine permissions (and Base permissions) form the core of the visibility and asset inventory capabilities of Cortex Cloud. These permissions provide the foundational access necessary for continuous asset discovery and Cloud Security Posture Management (CSPM) scanning across your cloud estate.

The following table lists the roles and policies that Cortex Cloud uses for Discovery Engine:

| Role or policy | Description | Created when |
| --- | --- | --- |
| [Actions Role (cortex-actions-{suffix})](discovery-engine/actions-role-cortex-actions-suffix.md) | Custom Azure RBAC role with the read-like posture-assessment actions Cortex Cloud needs in addition to plain reads. | All onboarding scopes. |
| [Reader Role (cortex-reader-{suffix})](discovery-engine/reader-role-cortex-reader-suffix.md) | This custom Azure RBAC role grants read-only access to Azure resource metadata via the `*/read` action. | All onboarding scopes. |
| [Microsoft Graph Application (GRAPH_API)](discovery-engine/microsoft-graph-application-graph-api.md) | Microsoft Graph application permissions that Cortex Cloud uses to read your Microsoft Entra ID directory for cloud infrastructure entitlement management (CIEM) and Entra ID posture assessment. | Tenant scope and Entra ID-only onboarding. Management group scope, only with an Azure Resource Manager (ARM) template. |
