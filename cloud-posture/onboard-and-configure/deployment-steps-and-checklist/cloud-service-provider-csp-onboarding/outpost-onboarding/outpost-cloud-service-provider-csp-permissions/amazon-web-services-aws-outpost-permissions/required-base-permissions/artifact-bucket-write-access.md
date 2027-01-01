---
description: >-
  Review the AWS policy that lets the Cortex Cloud DSPM scanner read and write
  objects in the artifact buckets of an outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Artifact bucket read and write policy (artifact-bucket-write-access)

Customer-managed policy that lets the DSPM scanner read and write objects in the outpost's artifact buckets. DSPM scans use the artifact buckets to store temporary data.

|                  |                                                                                                     |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                  |
| Attached to      | The DSPM scanner role: `dspm_scanner` (Terraform) or `{name-prefix}-dspm-scanner` (CloudFormation). |
| Assignment scope | Outpost account only.                                                                               |
| Used by          | The DSPM scanner VMs, to read and store DSPM scan data.                                             |

**`artifact-bucket-write-access` permissions:**

| Permission               | Purpose                                                                                                                                                                                                                                   | Scope                           |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| `s3:GetObject`           | Download an object from an S3 bucket. This permission enables Cortex to retrieve configuration templates, input data, or logs from specified buckets. It is essential for the operation of the outpost and the retrieval of scan results. | Objects in the artifact buckets |
| `s3:GetObjectAttributes` | Get object attributes. This allows Cortex to retrieve system metadata and attributes for S3 objects, such as size or modification time, without downloading the entire file. This is useful for checking file status before processing.   | Objects in the artifact buckets |
| `s3:PutObject`           | Upload scan results / artifacts / logs / CF template to S3.                                                                                                                                                                               | Objects in the artifact buckets |
