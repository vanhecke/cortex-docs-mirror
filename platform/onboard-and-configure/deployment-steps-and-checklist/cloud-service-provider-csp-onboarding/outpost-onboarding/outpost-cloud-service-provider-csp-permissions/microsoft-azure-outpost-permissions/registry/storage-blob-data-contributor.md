# Storage Blob Data Contributor (Built-in role)
> Review the Microsoft Azure role that lets the Cortex registry scanner store scan results in an outpost.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/registry/storage-blob-data-contributor, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/registry/storage-blob-data-contributor

Microsoft built-in role that lets the registry scanner read scan input from, and write results to, the outpost's communication containers.

Created: For every outpost.
Assigned to: The registry scanner managed identity (`registry-{suffix}`).
Assignment scope: Outpost resource group only. The role can read and write blobs only in the communication containers.
Used by: The registry scanner VMs, to read scan input and store scan results.

**Storage Blob Data Contributor permissions:**

| Permission | Purpose |
|---|---|
| **Storage Blob Data Contributor** (built-in) | Built-in role granting the registry scanner read/write access to communication blob storage (input/output containers). Conditioned to `*bc-sc*` containers. |
