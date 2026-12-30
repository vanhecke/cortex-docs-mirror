# Storage Blob Data Contributor (Built-in role)

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Log Collection permissions > Storage Blob Data Contributor (Built-in role)
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role
Applies to: Cortex Cloud, Cortex Data Security
Products: cortex-cloud-runtime, cortex-cloud
Summary: Review the Microsoft Azure permissions that Cortex Cloud requests for the Storage Blob Data Contributor (Built-in role) in the Log Collection capability.

Microsoft built-in Azure RBAC role granting read, write, and delete access to blob data in a Storage Account. Permissions are maintained and documented by Microsoft, and are not listed here.

|  |  |
| --- | --- |
| Created when | Audit Logs capability enabled. |
| Assigned to | Customer-owned Audit UAMI `cortexAuditUAMI-{suffix}`. |
| Assignment scope | The Cortex Cloud-created Storage Account cxa{suffix} only. No access to any customer-owned Storage Account. |
| Used by | Cortex Cloud, to write Event Hub processing checkpoints (offsets and sequence numbers, no customer data). |
