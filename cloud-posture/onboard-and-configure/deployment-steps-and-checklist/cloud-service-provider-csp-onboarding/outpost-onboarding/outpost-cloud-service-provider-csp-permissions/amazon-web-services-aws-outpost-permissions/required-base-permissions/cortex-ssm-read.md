---
description: >-
  Review the AWS policy that lets the Cortex Cloud outpost scanners read
  parameters.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Parameter Store read policy (cortex-ssm-read)

Customer-managed policy that lets the scanners read the outpost's parameters in AWS Systems Manager Parameter Store. It covers only parameters that belong to the outpost.

|                  |                                                                                                                                                                                                                                    |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                                                                                                                                                 |
| Attached to      | The ADS, DSPM, and registry scanner roles: `ads-scanner`, `dspm_scanner`, and `registry_scanner` (Terraform), or `{name-prefix}-ads-scanner`, `{name-prefix}-dspm-scanner`, and `{name-prefix}-registry-scanner` (CloudFormation). |
| Assignment scope | Outpost account only.                                                                                                                                                                                                              |
| Used by          | The ADS, DSPM, and registry scanner VMs, to read the parameters that a scan needs.                                                                                                                                                 |

**`cortex-ssm-read` permissions:**

| Permission         | Purpose                                                                                                                                                                                                                                     | Scope                                                                                                                            |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `ssm:GetParameter` | Retrieve an SSM parameter. This permission allows Cortex to fetch stored secrets, such as credentials for unmanaged container registries or database connections, enabling the scanner to authenticate and access those resources securely. | Parameters in the outpost account whose names start with `cortex-outposts-` and that have the `managed_by: paloaltonetworks` tag |
