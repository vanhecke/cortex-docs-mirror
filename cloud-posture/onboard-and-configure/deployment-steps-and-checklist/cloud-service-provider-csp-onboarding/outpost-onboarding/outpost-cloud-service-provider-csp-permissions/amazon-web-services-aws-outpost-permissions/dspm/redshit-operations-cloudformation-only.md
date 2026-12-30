---
description: >-
  Review the Amazon Web Services (AWS) outpost permissions that Cortex Cloud
  requests for the redshit-operations (CloudFormation only) policy in the DSPM
  module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# redshit-operations (CloudFormation only)

The following AWS permissions are granted by the `redshit-operations` (CloudFormation only) policy.

| Permission                            | Scope | Used By IAM Roles                                  | Description                                                                                                                                                                                           |
| ------------------------------------- | ----- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `redshift-data:BatchExecuteStatement` | `*`   | `gcp_saas_role` (via CloudFormation template only) | Execute a batch of SQL statements. This allows Cortex to run multiple queries simultaneously against a Redshift cluster, improving the efficiency of data classification and discovery tasks.         |
| `redshift-data:CancelStatement`       | `*`   | `gcp_saas_role` (via CloudFormation template only) | Cancel a SQL statement. This permission enables Cortex to stop a long-running or erroneous query, preventing unnecessary resource consumption on the Redshift cluster.                                |
| `redshift-data:Describe*`             | `*`   | `gcp_saas_role` (via CloudFormation template only) | Describe SQL execution status. This provides detailed information about the state of a running or completed query, allowing Cortex to track progress and troubleshoot any issues with data retrieval. |
| `redshift-data:List*`                 | `*`   | `gcp_saas_role` (via CloudFormation template only) | List SQL statements. This provides a history of queries executed against the cluster, helping Cortex verify that its operations were submitted and processed correctly.                               |
