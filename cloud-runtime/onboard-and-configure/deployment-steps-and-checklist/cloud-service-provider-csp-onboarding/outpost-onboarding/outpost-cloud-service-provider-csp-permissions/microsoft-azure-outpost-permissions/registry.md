---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud uses for registry
  scans in an outpost, organized by role.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Registry permissions

Registry permissions let the outpost scan the images in your container registries. The scanner reads the registry credentials that it needs and stores the scan results in the outpost.

The following table lists the roles that registry scanning uses:

| Role or policy                                                                          | Description                                                                                                                                | Created                                                                                                                                     |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| [Storage Blob Data Contributor (Built-in role)](registry/storage-blob-data-contributor) | Lets the registry scanner read scan input and write scan results. Can read and write blobs only in the outpost's communication containers. | For every outpost                                                                                                                           |
| [Key Vault access policy](registry/key-vault-access-policy)                             | Lets the registry scanner get and list the secrets that a scan needs. Read-only. Covers only the outpost key vault.                        | For outposts that you deployed with an earlier template. The current template gives the same access through a read-only Azure role instead. |
