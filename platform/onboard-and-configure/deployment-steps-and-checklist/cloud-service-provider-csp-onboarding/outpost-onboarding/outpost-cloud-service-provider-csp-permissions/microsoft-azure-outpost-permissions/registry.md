# Registry permissions
> Review the Microsoft Azure permissions that Cortex uses for registry scans in an outpost, organized by role.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/registry, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/registry

Registry permissions let the outpost scan the images in your container registries. The scanner reads the registry credentials that it needs and stores the scan results in the outpost.

The following table lists the roles that registry scanning uses:

| Role or policy | Description | Created |
|---|---|---|
| [Storage Blob Data Contributor (Built-in role)](registry/storage-blob-data-contributor.md) | Lets the registry scanner read scan input and write scan results. Can read and write blobs only in the outpost's communication containers. | For every outpost |
| [Key Vault access policy](registry/key-vault-access-policy.md) | Lets the registry scanner get and list the secrets that a scan needs. Read-only. Covers only the outpost key vault. | For outposts that you deployed with an earlier template. The current template gives the same access through a read-only Azure role instead. |
