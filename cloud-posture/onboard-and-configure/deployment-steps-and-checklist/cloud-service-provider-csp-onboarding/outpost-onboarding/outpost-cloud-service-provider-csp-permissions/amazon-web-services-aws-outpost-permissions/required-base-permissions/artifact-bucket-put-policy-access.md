---
description: >-
  Review the Amazon Web Services (AWS) outpost permissions that Cortex Cloud
  requests for the artifact-bucket-put-policy-access policy in the Required base
  permissions module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# artifact-bucket-put-policy-access

The following AWS permissions are granted by the `artifact-bucket-put-policy-access` policy.

| Permission           | Scope                                                                              | Used By IAM Roles | Description                                                                                                                                                                                                                   |
| -------------------- | ---------------------------------------------------------------------------------- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `s3:GetBucketPolicy` | The bucket must be owned by the user's current AWS account.                        | `gcp_saas_role`   | Retrieve the bucket policy. This allows Cortex to verify the access permissions configured on the artifact bucket, ensuring that the policy allows the necessary access for the outpost and scanner roles.                    |
| `s3:PutBucketPolicy` | S3 buckets that users own and whose name begins with the prefix: `${bucket_name}-` | `gcp_saas_role`   | Update the bucket policy. This permission allows Cortex to apply or update the resource-based policy on the artifact bucket. This ensures that the bucket is correctly secured and that only authorized entities have access. |
