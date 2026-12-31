# Reader Role (cortex-reader-{suffix})
> Review the Microsoft Azure permissions that Cortex requests for the Reader Role (cortex-reader-{suffix}) in the Discovery Engine capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/reader-role-cortex-reader-suffix

This custom Azure RBAC role grants read-only access to Azure resource metadata via the `*/read` action. No resource is ever created, modified, or deleted.

Created when: All onboarding scopes.
Assigned to: Cortex Service Principal.
Assignment scope: Matches the onboarded scope.
Used by: Cortex asset discovery to read metadata across the Azure resource types Cortex scans.

**`cortex-reader-{suffix}` permissions:**

| Permission | Description |
|---|---|
| \*/read | Provide read-only access to get metadata of all managed data assets. Cortex uses this broad read permission to inventory and assess the security posture of all Azure resources without making any modifications. |
