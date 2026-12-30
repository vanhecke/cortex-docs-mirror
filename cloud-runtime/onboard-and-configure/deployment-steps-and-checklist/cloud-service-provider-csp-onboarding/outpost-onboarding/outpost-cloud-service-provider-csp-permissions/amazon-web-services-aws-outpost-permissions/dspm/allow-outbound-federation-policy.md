---
description: >-
  Review the Amazon Web Services (AWS) outpost permissions that Cortex Cloud
  requests for the allow_outbound_federation_policy policy in the DSPM module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# allow\_outbound\_federation\_policy

The following AWS permissions are granted by the `allow_outbound_federation_policy` policy.

| Permission                | Scope                                                                      | Used By IAM Roles | Description                                                                                         |
| ------------------------- | -------------------------------------------------------------------------- | ----------------- | --------------------------------------------------------------------------------------------------- |
| `sts:GetWebIdentityToken` | Resource belongs to Web Outbound Identity enbled in outpost for DBaaS DSPM | `dspm_scanner`    | Retrieve web outbound identity token for token exchange in DBaaS like Databricks and MongoDB Atlas. |
