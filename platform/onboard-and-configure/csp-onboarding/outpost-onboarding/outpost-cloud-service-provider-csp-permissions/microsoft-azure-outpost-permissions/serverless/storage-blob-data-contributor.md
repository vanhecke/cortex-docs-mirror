# Storage Blob Data Contributor (Built-in role)
> Review the Microsoft Azure role that lets the Cortex Data Security serverless scanner store scan results in an outpost.
Applies to: DSPM
src: data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/serverless/storage-blob-data-contributor

Microsoft built-in role that lets the serverless scanner read scan input from, and write results to, the outpost's communication containers.

Created: For every outpost.
Assigned to: The serverless scanner managed identity (`serverless-{suffix}`).
Assignment scope: Outpost resource group only. The role can read and write blobs only in the communication containers.
Used by: The serverless scanner VMs, to read scan input and store scan results.

**Storage Blob Data Contributor permissions:**

| Permission | Purpose |
|---|---|
| **Storage Blob Data Contributor** (built-in) | Built-in role granting the serverless scanner read/write access to communication blob storage (input/output containers). Conditioned to `*bc-sc*` containers. |
