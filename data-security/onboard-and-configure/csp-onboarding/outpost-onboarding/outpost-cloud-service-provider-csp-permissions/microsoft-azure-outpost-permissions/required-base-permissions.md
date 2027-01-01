---
description: >-
  Review the Microsoft Azure base permissions that every Cortex Data Security
  outpost needs, organized by role.
tags:
  - cortex-data-security
---

# Required base permissions

Required base permissions let Cortex Data Security run the outpost. Cortex Data Security creates temporary scanner VMs, exchanges scan data with them through Azure storage, and deletes the VMs after the scan.

The following table lists the roles that every outpost uses:

| Role or policy                                                                                                         | Description                                                                                                                                                                                                    | Created                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| [Main outpost role ({resource-group-name}-cortex-role)](required-base-permissions/wo-role)                             | Lets Cortex Data Security create, network, and delete the temporary scanner and proxy VMs. Covers only the outpost's resource group and, if **Outpost networking** is set to **Custom**, your virtual network. | For every outpost                                                                                                                          |
| [Storage Blob Data Contributor (Built-in role)](required-base-permissions/storage-blob-data-contributor)               | Lets Cortex Data Security exchange scan data with the scanners. Can read and write blobs only in the outpost's communication containers.                                                                       | For every outpost                                                                                                                          |
| [Storage Queue Data Message Processor (Built-in role)](required-base-permissions/storage-queue-data-message-processor) | Lets Cortex Data Security read and process messages about new scan data. Covers only the outpost's communication queues.                                                                                       | For every outpost                                                                                                                          |
| [Key Vault access policy](required-base-permissions/key-vault-access-policy)                                           | Lets Cortex Data Security create, read, and delete the secrets that the outpost uses. Covers only the outpost key vault.                                                                                       | For outposts that you deployed with an earlier template. The current template gives the same access through the main outpost role instead. |
