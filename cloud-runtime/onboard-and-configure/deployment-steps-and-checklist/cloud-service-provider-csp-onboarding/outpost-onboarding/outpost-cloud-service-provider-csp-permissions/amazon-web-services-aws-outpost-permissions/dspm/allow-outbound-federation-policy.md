---
description: >-
  Review the AWS policy that lets the Cortex Cloud DSPM scanner request identity
  tokens.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Outbound identity federation policy (allow\_outbound\_federation\_policy)

Customer-managed policy that lets the DSPM scanner request short-lived identity tokens from AWS. The scanner exchanges a token for access to a database service, so that no long-lived credentials are needed.

|                  |                                                                                                     |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                  |
| Attached to      | The DSPM scanner role: `dspm_scanner` (Terraform) or `{name-prefix}-dspm-scanner` (CloudFormation). |
| Assignment scope | Outpost account.                                                                                    |
| Used by          | The DSPM scanner VMs, to authenticate to the database services that they scan.                      |

**`allow_outbound_federation_policy` permissions:**

| Permission                | Purpose                                                                                             | Scope                                                                           |
| ------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `sts:GetWebIdentityToken` | Retrieve web outbound identity token for token exchange in DBaaS like Databricks and MongoDB Atlas. | Tokens for audiences that match `*.dspm.cortex.local`, valid for up to one hour |
