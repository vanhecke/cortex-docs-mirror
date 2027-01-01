---
description: >-
  Review the AWS policy that lets the Cortex Cloud outpost scanners exchange
  scan data through the communication buckets.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Scanner bucket access policy (scanner-communications-bucket-access)

Customer-managed policy that lets the scanners read scan input from, and write results to, the outpost's communication buckets. The scanner VMs don't connect to Cortex Cloud directly.

|                  |                                                                                                                                                                                                                                                                                                             |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                                                                                                                                                                                                                          |
| Attached to      | The ADS, DSPM, registry, and serverless scanner roles: `ads-scanner`, `dspm_scanner`, `registry_scanner`, and `scanner_of_serverless` (Terraform), or `{name-prefix}-ads-scanner`, `{name-prefix}-dspm-scanner`, `{name-prefix}-registry-scanner`, and `{name-prefix}-serverless-scanner` (CloudFormation). |
| Assignment scope | Outpost account only.                                                                                                                                                                                                                                                                                       |
| Used by          | The scanner VMs, to read scan input and store scan results.                                                                                                                                                                                                                                                 |

**`scanner-communications-bucket-access` permissions:**

| Permission               | Purpose                                                                                                                                                                                                                                   | Scope                                |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| `s3:GetObject`           | Download an object from an S3 bucket. This permission enables Cortex to retrieve configuration templates, input data, or logs from specified buckets. It is essential for the operation of the outpost and the retrieval of scan results. | Objects in the communication buckets |
| `s3:GetObjectAttributes` | Get object attributes. This allows Cortex to retrieve system metadata and attributes for S3 objects, such as size or modification time, without downloading the entire file. This is useful for checking file status before processing.   | Objects in the communication buckets |
| `s3:ListBucket`          | List bucket contents. This permission allows Cortex to view the objects within specific S3 buckets. It is necessary to identify available input files, logs, or templates that need to be processed.                                      | Communication buckets                |
| `s3:PutObject`           | Upload scan results / artifacts / logs / CF template to S3.                                                                                                                                                                               | Objects in the communication buckets |
