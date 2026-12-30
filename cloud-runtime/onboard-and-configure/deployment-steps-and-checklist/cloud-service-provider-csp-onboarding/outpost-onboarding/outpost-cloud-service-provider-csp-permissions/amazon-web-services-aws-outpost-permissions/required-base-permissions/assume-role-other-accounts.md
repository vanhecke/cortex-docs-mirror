---
description: >-
  Review the Amazon Web Services (AWS) outpost permissions that Cortex Cloud
  requests for the assume-role-other-accounts policy in the Required base
  permissions module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# assume-role-other-accounts

The following AWS permissions are granted by the `assume-role-other-accounts` policy.

| Permission       | Scope                                                                 | Used By IAM Roles                                                            | Description                                                                                                                                                                                                                                                       |
| ---------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sts:AssumeRole` | Resource belongs to a different AWS account than the current account. | `dspm_scanner`, `registry_scanner`, `scanner_of_serverless`, `gcp_saas_role` | Assume an IAM role. This permission allows the outpost to temporarily adopt the permissions of another role, typically in a different account. This is the mechanism used to perform cross-account scanning or to elevate privileges for specific tasks securely. |
