# Discovery Engine permissions
> Review the Microsoft Azure Discovery Engine permissions that Cortex XDR requests during cloud onboarding, organized by role and policy.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine

The Discovery Engine permissions (and Base permissions) form the core of Cortex XDR's visibility and asset inventory capabilities. These permissions provide the foundational access necessary for continuous asset discovery and Cloud Security Posture Management (CSPM) scanning across your cloud estate.

The following table lists the roles and policies that Cortex XDR uses for Discovery Engine:

| Role or policy | Description | Created when |
|---|---|---|
| [Actions Role (cortex-actions-{suffix})](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/actions-role-cortex-actions-suffix.md) | Custom Azure RBAC role with the read-like posture-assessment actions Cortex XDR needs in addition to plain reads. | All onboarding scopes. |
| [Reader Role (cortex-reader-{suffix})](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix.md) | This custom Azure RBAC role grants read-only access to Azure resource metadata via the `*/read` action. | All onboarding scopes. |
| [Microsoft Graph Application (GRAPH\_API)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/microsoft-graph-application-graph-api.md) | Microsoft Graph application permissions that Cortex XDR uses to read your Microsoft Entra ID directory for cloud infrastructure entitlement management (CIEM) and Entra ID posture assessment. | Tenant scope and Entra ID-only onboarding. Management group scope, only with an Azure Resource Manager (ARM) template. |
