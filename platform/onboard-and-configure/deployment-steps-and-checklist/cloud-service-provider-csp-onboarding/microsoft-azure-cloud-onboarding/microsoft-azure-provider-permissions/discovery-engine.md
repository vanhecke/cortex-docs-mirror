# Discovery Engine permissions
> Review the Microsoft Azure Discovery Engine permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine

[only CLOUD-PM]

The Discovery Engine permissions (and Base permissions) form the core of Cortex Cloud's visibility and asset inventory capabilities. These permissions provide the foundational access necessary for continuous asset discovery and Cloud Security Posture Management (CSPM) scanning across your cloud estate.

[/only]

[only CLOUD-RT]

The Discovery Engine permissions (and Base permissions) form the core of the visibility and asset inventory capabilities of Cortex Cloud. These permissions provide the foundational access necessary for continuous asset discovery and Cloud Security Posture Management (CSPM) scanning across your cloud estate.

[/only]

The following table lists the roles and policies that Cortex uses for Discovery Engine:

| Role or policy | Description | Created when |
|---|---|---|
| [Actions Role (cortex-actions-{suffix})](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/actions-role-cortex-actions-suffix.md) | Custom Azure RBAC role with the read-like posture-assessment actions Cortex needs in addition to plain reads. | All onboarding scopes. |
| [Reader Role (cortex-reader-{suffix})](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix.md) | This custom Azure RBAC role grants read-only access to Azure resource metadata via the `*/read` action. | All onboarding scopes. |
| [Microsoft Graph Application (GRAPH\_API)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/microsoft-graph-application-graph-api.md) | Microsoft Graph application permissions that Cortex uses to read your Microsoft Entra ID directory for cloud infrastructure entitlement management (CIEM) and Entra ID posture assessment. | Tenant scope and Entra ID-only onboarding. Management group scope, only with an Azure Resource Manager (ARM) template. |
