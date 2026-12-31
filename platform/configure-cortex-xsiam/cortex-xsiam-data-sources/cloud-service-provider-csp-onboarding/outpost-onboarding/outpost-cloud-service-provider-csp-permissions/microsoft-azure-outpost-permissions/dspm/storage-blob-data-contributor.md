# Storage Blob Data Contributor
> Review the Microsoft Azure outpost permissions that Cortex XSIAM requests for the Storage Blob Data Contributor role in the DSPM module.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm/storage-blob-data-contributor

[shared B0035]

| Permission | Assigned To (Component) | Applies To (Scope) | Principal (Identity) | Description |
|---|---|---|---|---|
| **Storage Blob Data Contributor** (built-in) | `cortex-<resources_sufix>` (Resource Group) \[Condition: container `*bc-sc*` input/output paths AND `*artifact*`] | Resource group | dspm (`dspm-outpost-id`) managed identity | Built-in role granting the DSPM scanner read/write access to communication blob storage and artifact containers. Conditioned to `*bc-sc*` and `*artifact*` containers. |
