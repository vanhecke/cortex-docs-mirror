# Data Security Posture Management (DSPM) permissions
> Review the Microsoft Azure permissions that Cortex uses for DSPM scans in an outpost, organized by role.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm

DSPM permissions let the outpost scan your data stores for sensitive data. The outpost connects to the data stores over private endpoints, so that the traffic doesn't cross the public internet. It then deletes the temporary resources that it created for the scan.

The following table lists the roles that DSPM uses:

| Role or policy | Description | Created |
|---|---|---|
| [Private endpoint role ({resource-group-name}-private-endpoint-role)](../../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm/private-endpoint-role.md) | Lets Cortex create, read, and delete the private endpoints for scans, so that scanners reach your data without public network access. Covers only the outpost's resource group. | For every outpost |
| [Main outpost role ({resource-group-name}-cortex-role)](dspm/wo-role.md) | Lets Cortex create, read, and delete the temporary disks for scans. Covers only the outpost's resource group and, if **Outpost networking** is set to **Custom**, your virtual network. | For every outpost |
| [Storage Blob Data Contributor (Built-in role)](dspm/storage-blob-data-contributor.md) | Lets the DSPM scanner read scan input and write scan data and results. Can read and write blobs only in the outpost's communication and artifact containers. | For every outpost |
| [Key Vault access policy](dspm/key-vault-access-policy.md) | Lets the DSPM scanner get and list the secrets that a scan needs. Read-only. Covers only the outpost key vault. | For outposts that you deployed with an earlier template. The current template gives the same access through a read-only Azure role instead. |
