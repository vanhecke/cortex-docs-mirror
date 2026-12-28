---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud requests for the ADS
  Scanned Assets Role (ADSScannedAssetsRole-{suffix}) in the Agentless Disk
  Scanning (ADS) capability.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# ADS Scanned Assets Role (ADSScannedAssetsRole-{suffix})

Custom Azure RBAC role granting read access to compute inventory and disks, and time-limited read access to the contents of a managed disk.

|                  |                                                                                                                                                                                                                                                            |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created when     | ADS capability enabled.                                                                                                                                                                                                                                    |
| Assigned to      | Cortex Cloud Service Principal.                                                                                                                                                                                                                            |
| Assignment scope | Matches the onboarded scope.                                                                                                                                                                                                                               |
| Used by          | <p>Cortex Cloud ADS during discovery and at the start of a scan run, to:</p><ul><li>Identify which virtual machines and images are in scope.</li><li>Locate the disks to snapshot.</li><li>Obtain temporary read access to that disk's contents.</li></ul> |

**`ADSScannedAssetsRole-{suffix}` permissions:**

| Permission                                       | Description                                                                                                                                                                                                                                                                                                                                                        |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Microsoft.Compute/virtualMachines/read           | Enable reading VM configurations. Cortex Cloud uses this to inventory virtual machines and identify those requiring security scanning.                                                                                                                                                                                                                             |
| Microsoft.Compute/images/read                    | Read managed images in order to create disks for image scanning. Cortex Cloud uses this to inventory managed VM images and identify those requiring security assessment and vulnerability scanning as part of agentless disk scanning operations.                                                                                                                  |
| Microsoft.Compute/galleries/images/read          | Read gallery images in order to create disks for image scanning. Cortex Cloud uses this to inventory VM images and identify those requiring security assessment and vulnerability scanning as part of agentless disk scanning operations.                                                                                                                          |
| Microsoft.Compute/galleries/images/versions/read | Read gallery image version details within Cortex Cloud-managed resource groups. Cortex Cloud uses this to track the status of temporary image versions created during image scanning operations.                                                                                                                                                                   |
| Microsoft.Compute/disks/beginGetAccess/action    | Issue a time-limited SAS URL that begins to grant read access to the contents of a managed disk. This is how the scanner reads disk data to assess it for vulnerabilities, so it is a data-access grant rather than a metadata read. The access is time-limited and read-only, and Cortex Cloud can delete or modify resources only within its own resource group. |
| Microsoft.Compute/disks/read                     | Read customer disk metadata and properties across the onboarded subscription. Cortex Cloud needs this read access to locate the disks it snapshots for scanning, and to identify disk states such as dangling disks for accurate inventory. This is read-only access to disk information, not to disk contents.                                                    |
