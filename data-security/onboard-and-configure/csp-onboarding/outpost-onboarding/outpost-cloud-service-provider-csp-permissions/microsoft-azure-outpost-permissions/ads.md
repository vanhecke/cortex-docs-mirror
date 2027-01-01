---
description: >-
  Review the Microsoft Azure permissions that Cortex Data Security uses for ADS
  scans in an outpost, organized by role.
tags:
  - cortex-data-security
---

# Agentless Disk Scanning (ADS) permissions

ADS permissions let the outpost scan the disks of your workloads without an agent. Cortex Data Security creates temporary disks for the scan and deletes them after the scan.

The following table lists the roles that ADS uses:

| Role or policy                                                                     | Description                                                                                                                                                                                           | Created           |
| ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| [Main outpost role ({resource-group-name}-cortex-role)](ads/wo-role)               | Lets Cortex Data Security create, read, and delete the temporary disks for scans. Covers only the outpost's resource group and, if **Outpost networking** is set to **Custom**, your virtual network. | For every outpost |
| [Storage Blob Data Contributor (Built-in role)](ads/storage-blob-data-contributor) | Lets the ADS scanner read scan input and write scan results. Can read and write blobs only in the outpost's communication containers.                                                                 | For every outpost |
