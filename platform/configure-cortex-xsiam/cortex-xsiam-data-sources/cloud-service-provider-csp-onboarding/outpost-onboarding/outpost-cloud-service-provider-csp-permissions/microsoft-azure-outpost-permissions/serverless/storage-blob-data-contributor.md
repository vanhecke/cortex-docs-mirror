# Storage Blob Data Contributor
> Review the Microsoft Azure outpost permissions that Cortex XSIAM requests for the Storage Blob Data Contributor role in the Serverless module.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/serverless/storage-blob-data-contributor

[shared B0035]

| Permission | Assigned To (Component) | Applies To (Scope) | Principal (Identity) | Description |
|---|---|---|---|---|
| **Storage Blob Data Contributor** (built-in) | `cortex-<resources_sufix>` (Resource Group) \[Condition: container `*bc-sc*` input/output paths] | Resource group | serverless (`serverless-outpost-id`) managed identity | Built-in role granting the serverless scanner read/write access to communication blob storage (input/output containers). Conditioned to `*bc-sc*` containers. |
