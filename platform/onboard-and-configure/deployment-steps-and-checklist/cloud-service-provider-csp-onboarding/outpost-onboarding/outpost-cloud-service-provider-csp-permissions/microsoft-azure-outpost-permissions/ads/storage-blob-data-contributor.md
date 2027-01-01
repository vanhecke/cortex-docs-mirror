# Storage Blob Data Contributor (Built-in role)
> Review the Microsoft Azure role that lets the Cortex ADS scanner store scan results in an outpost.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/ads/storage-blob-data-contributor, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/ads/storage-blob-data-contributor

Microsoft built-in role that lets the ADS scanner read scan input from, and write results to, the outpost's communication containers.

Created: For every outpost.
Assigned to: The ADS scanner managed identity (`saas-{suffix}`).
Assignment scope: Outpost resource group only. The role can read and write blobs only in the communication containers.
Used by: The ADS scanner VMs, to read scan input and store scan results.

**Storage Blob Data Contributor permissions:**

| Permission | Purpose |
|---|---|
| **Storage Blob Data Contributor** (built-in) | Built-in role granting the ADS/agentless scanner read/write access to communication blob storage (input/output containers). Conditioned to `*bc-sc*` containers. |
