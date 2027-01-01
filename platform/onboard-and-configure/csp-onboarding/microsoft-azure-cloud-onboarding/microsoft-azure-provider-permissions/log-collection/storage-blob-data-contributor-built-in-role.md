# Storage Blob Data Contributor (Built-in role)
> Review the Microsoft Azure permissions that Cortex Data Security requests for the Storage Blob Data Contributor (Built-in role) in the Log Collection capability.
Applies to: DSPM
Other versions: CLOUD-PM CLOUD-RT `../../../../deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role.md`; XDR `../../../../../configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role.md`; XSIAM `../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role.md`
src: data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role

Microsoft built-in Azure RBAC role granting read, write, and delete access to blob data in a Storage Account. Permissions are maintained and documented by Microsoft, and are not listed here.

Created when: Audit Logs capability enabled.
Assigned to: Customer-owned Audit UAMI `cortexAuditUAMI-{suffix}`.
Assignment scope: The Cortex Data Security-created Storage Account cxa{suffix} only. No access to any customer-owned Storage Account.
Used by: Cortex Data Security, to write Event Hub processing checkpoints (offsets and sequence numbers, no customer data).
