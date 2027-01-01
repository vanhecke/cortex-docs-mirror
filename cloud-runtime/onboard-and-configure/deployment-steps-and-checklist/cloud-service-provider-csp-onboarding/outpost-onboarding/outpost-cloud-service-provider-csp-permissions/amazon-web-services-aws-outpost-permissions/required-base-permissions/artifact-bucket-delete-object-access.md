---
description: >-
  Review the AWS policy that lets Cortex Cloud delete objects from the artifact
  buckets of an outpost.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Artifact bucket delete policy (artifact-bucket-delete-object-access)

Customer-managed policy that lets Cortex Cloud delete objects from the outpost's artifact buckets. DSPM scans use the artifact buckets to store temporary data.

|                  |                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                    |
| Attached to      | The main outpost role: `gcp_saas_role` (Terraform) or `{name-prefix}-gcp-saas-role` (CloudFormation). |
| Assignment scope | Outpost account only.                                                                                 |
| Used by          | Cortex Cloud, to remove DSPM scan data that is no longer needed.                                      |

**`artifact-bucket-delete-object-access` permissions:**

| Permission        | Purpose                                                                                                                                                                                                   | Scope                           |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| `s3:DeleteObject` | Delete an object from an S3 bucket. This permission allows Cortex to remove temporary artifacts, logs, or results stored in the artifact bucket after they have been processed, ensuring storage hygiene. | Objects in the artifact buckets |
