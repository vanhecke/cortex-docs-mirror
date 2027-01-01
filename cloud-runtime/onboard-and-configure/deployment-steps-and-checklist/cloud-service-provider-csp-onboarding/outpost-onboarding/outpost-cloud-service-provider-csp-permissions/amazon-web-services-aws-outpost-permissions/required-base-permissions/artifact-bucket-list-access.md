---
description: >-
  Review the AWS policy that lets Cortex Cloud and the DSPM scanner list the
  objects in the artifact buckets of an outpost.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Artifact bucket list policy (artifact-bucket-list-access)

Customer-managed policy that lets Cortex Cloud and the DSPM scanner list the objects in the outpost's artifact buckets. DSPM scans use the artifact buckets to store temporary data.

|                  |                                                                                                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Created          | For every outpost.                                                                                                                                                                   |
| Attached to      | The main outpost role and the DSPM scanner role: `gcp_saas_role` and `dspm_scanner` (Terraform), or `{name-prefix}-gcp-saas-role` and `{name-prefix}-dspm-scanner` (CloudFormation). |
| Assignment scope | Outpost account only.                                                                                                                                                                |
| Used by          | Cortex Cloud and the DSPM scanner VMs, to find DSPM scan data.                                                                                                                       |

**`artifact-bucket-list-access` permissions:**

| Permission      | Purpose                                                                                                                                                                                              | Scope            |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| `s3:ListBucket` | List bucket contents. This permission allows Cortex to view the objects within specific S3 buckets. It is necessary to identify available input files, logs, or templates that need to be processed. | Artifact buckets |
