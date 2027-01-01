---
description: >-
  Review the AWS policy that lets Cortex Cloud manage the bucket policies of the
  artifact buckets of an outpost.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Artifact bucket policy management (artifact-bucket-put-policy-access)

Customer-managed policy that lets Cortex Cloud read and update the bucket policies of the outpost's artifact buckets. A bucket policy controls who can access the bucket.

|                  |                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                    |
| Attached to      | The main outpost role: `gcp_saas_role` (Terraform) or `{name-prefix}-gcp-saas-role` (CloudFormation). |
| Assignment scope | Outpost account only.                                                                                 |
| Used by          | Cortex Cloud, to manage access to the artifact buckets for DSPM scans.                                |

**`artifact-bucket-put-policy-access` permissions:**

| Permission           | Purpose                                                                                                                                                                                                                       | Scope            |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| `s3:GetBucketPolicy` | Retrieve the bucket policy. This allows Cortex to verify the access permissions configured on the artifact bucket, ensuring that the policy allows the necessary access for the outpost and scanner roles.                    | Artifact buckets |
| `s3:PutBucketPolicy` | Update the bucket policy. This permission allows Cortex to apply or update the resource-based policy on the artifact bucket. This ensures that the bucket is correctly secured and that only authorized entities have access. | Artifact buckets |
