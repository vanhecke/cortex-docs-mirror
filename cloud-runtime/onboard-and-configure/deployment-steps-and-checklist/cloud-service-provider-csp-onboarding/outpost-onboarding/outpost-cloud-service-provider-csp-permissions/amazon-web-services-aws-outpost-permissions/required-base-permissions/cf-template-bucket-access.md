---
description: >-
  Review the Amazon Web Services (AWS) outpost permissions that Cortex Cloud
  requests for the cf-template-bucket-access policy in the Required base
  permissions module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# cf-template-bucket-access

The following AWS permissions are granted by the `cf-template-bucket-access` policy.

| Permission      | Scope                                                                                                                                                                                                                                                                                                               | Used By IAM Roles                                                                                       | Description                                                                                                                                                                                                                               |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `s3:GetObject`  | Users can read (download) any file from the `${cf_template_bucket}`. Also, users can read files from any S3 bucket they own that begins with the prefix `${bucket_name}-`, with specific access paths defined for the general bucket contents and files within the `output/`, `input/`, and `output/logs/` folders. | `dspm_scanner`, `gcp_saas_role`, `proxy_vm`, `ads_scanner`, `registry_scanner`, `scanner_of_serverless` | Download an object from an S3 bucket. This permission enables Cortex to retrieve configuration templates, input data, or logs from specified buckets. It is essential for the operation of the outpost and the retrieval of scan results. |
| `s3:ListBucket` | Users can view: The list of contents for the specific `${cf_template_bucket}` and the contents of any S3 bucket they own that has a name starting with the prefix `${bucket_name}-`                                                                                                                                 | `gcp_saas_role`, `dspm_scanner`, `proxy_vm`, `ads_scanner`, `registry_scanner`, `scanner_of_serverless` | List bucket contents. This permission allows Cortex to view the objects within specific S3 buckets. It is necessary to identify available input files, logs, or templates that need to be processed.                                      |
| `s3:PutObject`  | Communication buckets, artifact bucket, cf-template bucket, owned by the current AWS account.                                                                                                                                                                                                                       | `dspm_scanner`, `gcp_saas_role`, `proxy_vm`, `ads_scanner`, `registry_scanner`, `scanner_of_serverless` | Upload scan results / artifacts / logs / CF template to S3.                                                                                                                                                                               |
