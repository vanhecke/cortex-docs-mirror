---
description: >-
  Review the Amazon Web Services (AWS) outpost permissions that Cortex Cloud
  requests for the cortex-ssm-read policy in the Required base permissions
  module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# cortex-ssm-read

The following AWS permissions are granted by the `cortex-ssm-read` policy.

| Permission         | Scope                                                                                                                                         | Used By IAM Roles                                 | Description                                                                                                                                                                                                                                 |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ssm:GetParameter` | SSM parameter named `cortex-outposts-...`, but only if that specific parameter resource is already tagged with `managed_by: paloaltonetworks` | `ads_scanner`, `dspm_scanner`, `registry_scanner` | Retrieve an SSM parameter. This permission allows Cortex to fetch stored secrets, such as credentials for unmanaged container registries or database connections, enabling the scanner to authenticate and access those resources securely. |
