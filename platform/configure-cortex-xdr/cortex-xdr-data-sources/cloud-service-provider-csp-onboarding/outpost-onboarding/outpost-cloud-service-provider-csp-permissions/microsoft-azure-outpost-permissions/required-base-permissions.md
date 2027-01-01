# Required base permissions
> Review the Microsoft Azure base permissions that every Cortex XDR outpost needs, organized by role.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/required-base-permissions

Required base permissions let Cortex XDR run the outpost. Cortex XDR creates temporary scanner VMs, exchanges scan data with them through Azure storage, and deletes the VMs after the scan.

The following table lists the roles that every outpost uses:

| Role or policy | Description | Created |
|---|---|---|
| [Main outpost role ({resource-group-name}-cortex-role)](required-base-permissions/wo-role.md) | Lets Cortex XDR create, network, and delete the temporary scanner and proxy VMs. Covers only the outpost's resource group and, if **Outpost networking** is set to **Custom**, your virtual network. | For every outpost |
| [Storage Blob Data Contributor (Built-in role)](required-base-permissions/storage-blob-data-contributor.md) | Lets Cortex XDR exchange scan data with the scanners. Can read and write blobs only in the outpost's communication containers. | For every outpost |
| [Storage Queue Data Message Processor (Built-in role)](../../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/required-base-permissions/storage-queue-data-message-processor.md) | Lets Cortex XDR read and process messages about new scan data. Covers only the outpost's communication queues. | For every outpost |
| [Key Vault access policy](required-base-permissions/key-vault-access-policy.md) | Lets Cortex XDR create, read, and delete the secrets that the outpost uses. Covers only the outpost key vault. | For outposts that you deployed with an earlier template. The current template gives the same access through the main outpost role instead. |
