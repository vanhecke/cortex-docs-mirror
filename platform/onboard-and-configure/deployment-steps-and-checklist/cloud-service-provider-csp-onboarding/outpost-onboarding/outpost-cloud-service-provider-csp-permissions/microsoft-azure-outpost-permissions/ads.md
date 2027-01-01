# Agentless Disk Scanning (ADS) permissions
> Review the Microsoft Azure permissions that Cortex uses for ADS scans in an outpost, organized by role.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/ads, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/ads

ADS permissions let the outpost scan the disks of your workloads without an agent. Cortex creates temporary disks for the scan and deletes them after the scan.

The following table lists the roles that ADS uses:

| Role or policy | Description | Created |
|---|---|---|
| [Main outpost role ({resource-group-name}-cortex-role)](ads/wo-role.md) | Lets Cortex create, read, and delete the temporary disks for scans. Covers only the outpost's resource group and, if **Outpost networking** is set to **Custom**, your virtual network. | For every outpost |
| [Storage Blob Data Contributor (Built-in role)](ads/storage-blob-data-contributor.md) | Lets the ADS scanner read scan input and write scan results. Can read and write blobs only in the outpost's communication containers. | For every outpost |
