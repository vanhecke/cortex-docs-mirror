# Storage Blob Data Contributor (Built-in role)
> Review the Microsoft Azure role that lets the Cortex DSPM scanner store scan data and results in an outpost.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm/storage-blob-data-contributor, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm/storage-blob-data-contributor

Microsoft built-in role that lets the DSPM scanner read and write blobs in the outpost's communication and artifact containers. The artifact containers store temporary data for DSPM scans.

Created: For every outpost.
Assigned to: The DSPM scanner managed identity (`dspm-{suffix}`).
Assignment scope: Outpost resource group only. The role can read and write blobs only in the communication and artifact containers.
Used by: The DSPM scanner VMs, to read scan input and store scan data and results.

**Storage Blob Data Contributor permissions:**

| Permission | Purpose |
|---|---|
| **Storage Blob Data Contributor** (built-in) | Built-in role granting the DSPM scanner read/write access to communication blob storage and artifact containers. Conditioned to `*bc-sc*` and `*artifact*` containers. |
