# Storage Blob Data Contributor (Built-in role)
> Review the Microsoft Azure permissions that Cortex requests for the Storage Blob Data Contributor (Built-in role) in the Log Collection capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role

Microsoft built-in Azure RBAC role granting read, write, and delete access to blob data in a Storage Account. Permissions are maintained and documented by Microsoft, and are not listed here.

[only XSIAM XDR]

Created when: Audit Logs capability enabled.
Assigned to: Customer-owned Audit UAMI cortexAuditUAMI-{suffix}.
Assignment scope: The Cortex-created Storage Account cxa{suffix} only. No access to any customer-owned Storage Account.
Used by: Cortex, to write Event Hub processing checkpoints (offsets and sequence numbers, no customer data).

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

Created when: Audit Logs capability enabled.
Assigned to: Customer-owned Audit UAMI `cortexAuditUAMI-{suffix}`.
Assignment scope: The Cortex-created Storage Account cxa{suffix} only. No access to any customer-owned Storage Account.
Used by: Cortex, to write Event Hub processing checkpoints (offsets and sequence numbers, no customer data).

[/only]
