---
description: >-
  Review the Microsoft Azure permissions that Cortex Data Security uses for DSPM
  scans in an outpost, organized by role.
tags:
  - cortex-data-security
---

# Data Security Posture Management (DSPM) permissions

DSPM permissions let the outpost scan your data stores for sensitive data. The outpost connects to the data stores over private endpoints, so that the traffic doesn't cross the public internet. It then deletes the temporary resources that it created for the scan.

The following table lists the roles that DSPM uses:

| Role or policy                                                                                    | Description                                                                                                                                                                                           | Created                                                                                                                                     |
| ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| [Private endpoint role ({resource-group-name}-private-endpoint-role)](dspm/private-endpoint-role) | Lets Cortex Data Security create, read, and delete the private endpoints for scans, so that scanners reach your data without public network access. Covers only the outpost's resource group.         | For every outpost                                                                                                                           |
| [Main outpost role ({resource-group-name}-cortex-role)](dspm/wo-role)                             | Lets Cortex Data Security create, read, and delete the temporary disks for scans. Covers only the outpost's resource group and, if **Outpost networking** is set to **Custom**, your virtual network. | For every outpost                                                                                                                           |
| [Storage Blob Data Contributor (Built-in role)](dspm/storage-blob-data-contributor)               | Lets the DSPM scanner read scan input and write scan data and results. Can read and write blobs only in the outpost's communication and artifact containers.                                          | For every outpost                                                                                                                           |
| [Key Vault access policy](dspm/key-vault-access-policy)                                           | Lets the DSPM scanner get and list the secrets that a scan needs. Read-only. Covers only the outpost key vault.                                                                                       | For outposts that you deployed with an earlier template. The current template gives the same access through a read-only Azure role instead. |
