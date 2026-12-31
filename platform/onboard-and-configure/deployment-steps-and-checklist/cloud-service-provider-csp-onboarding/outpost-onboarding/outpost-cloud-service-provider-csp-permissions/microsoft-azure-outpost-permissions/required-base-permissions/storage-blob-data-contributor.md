# Storage Blob Data Contributor
> Review the Microsoft Azure outpost permissions that Cortex requests for the Storage Blob Data Contributor role in the Required base permissions module.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/required-base-permissions/storage-blob-data-contributor, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/required-base-permissions/storage-blob-data-contributor

[shared B0035]

| Permission | Assigned To (Component) | Applies To (Scope) | Principal (Identity) | Description |
|---|---|---|---|---|
| **Storage Blob Data Contributor** (built-in) | `cortex-<resources_sufix>` (Resource Group) \[Condition: container `*bc-sc*` input/output paths] | Resource group | Outpost app registration SP | Built-in role granting read/write access to communication blob storage (input/output containers). Conditioned to `*bc-sc*` containers. |
