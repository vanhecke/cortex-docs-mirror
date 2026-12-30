---
description: >-
  Review the Amazon Web Services (AWS) outpost permissions that Cortex Cloud
  requests for the artifact-bucket-delete-object-access policy in the Required
  base permissions module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# artifact-bucket-delete-object-access

The following AWS permissions are granted by the `artifact-bucket-delete-object-access` policy.

| Permission        | Scope                                                       | Used By IAM Roles | Description                                                                                                                                                                                               |
| ----------------- | ----------------------------------------------------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `s3:DeleteObject` | The bucket must be owned by the user's current AWS account. | `gcp_saas_role`   | Delete an object from an S3 bucket. This permission allows Cortex to remove temporary artifacts, logs, or results stored in the artifact bucket after they have been processed, ensuring storage hygiene. |
