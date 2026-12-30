---
description: >-
  Review the Amazon Web Services (AWS) outpost permissions that Cortex Cloud
  requests for the artifact-bucket-list-access policy in the Required base
  permissions module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# artifact-bucket-list-access

The following AWS permissions are granted by the `artifact-bucket-list-access` policy.

| Permission      | Scope                                                                                                                                                                               | Used By IAM Roles                                                                                       | Description                                                                                                                                                                                          |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `s3:ListBucket` | Users can view: The list of contents for the specific `${cf_template_bucket}` and the contents of any S3 bucket they own that has a name starting with the prefix `${bucket_name}-` | `gcp_saas_role`, `dspm_scanner`, `proxy_vm`, `ads_scanner`, `registry_scanner`, `scanner_of_serverless` | List bucket contents. This permission allows Cortex to view the objects within specific S3 buckets. It is necessary to identify available input files, logs, or templates that need to be processed. |
