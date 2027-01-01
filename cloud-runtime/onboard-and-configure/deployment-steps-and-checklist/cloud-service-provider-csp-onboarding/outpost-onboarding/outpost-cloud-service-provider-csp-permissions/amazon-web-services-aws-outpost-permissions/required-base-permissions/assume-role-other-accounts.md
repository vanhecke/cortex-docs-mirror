---
description: >-
  Review the AWS policy that lets the Cortex Cloud outpost scanners assume roles
  in monitored accounts.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Cross-account access policy (assume-role-other-accounts)

Customer-managed policy that lets the scanners assume roles in the AWS accounts that you monitor. The policy doesn't grant access by itself. A role in the monitored account must also trust the scanner role.

|                  |                                                                                                                                                                                                                                                            |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                                                                                                                                                                         |
| Attached to      | The DSPM, registry, and serverless scanner roles: `dspm_scanner`, `registry_scanner`, and `scanner_of_serverless` (Terraform), or `{name-prefix}-dspm-scanner`, `{name-prefix}-registry-scanner`, and `{name-prefix}-serverless-scanner` (CloudFormation). |
| Assignment scope | Roles in AWS accounts other than the outpost account.                                                                                                                                                                                                      |
| Used by          | The DSPM, registry, and serverless scanner VMs, to reach the resources that they scan.                                                                                                                                                                     |

**`assume-role-other-accounts` permissions:**

| Permission       | Purpose                                                                                                                                                                                                                                                           | Scope                                                |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `sts:AssumeRole` | Assume an IAM role. This permission allows the outpost to temporarily adopt the permissions of another role, typically in a different account. This is the mechanism used to perform cross-account scanning or to elevate privileges for specific tasks securely. | Roles in AWS accounts other than the outpost account |
