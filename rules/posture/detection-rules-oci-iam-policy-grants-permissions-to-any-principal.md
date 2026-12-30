# OCI IAM Policy Grants Permissions to Any Principal

ID: posture/detection-rules-oci-iam-policy-grants-permissions-to-any-principal
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies OCI IAM policies that grant permissions to broad, non-specific principals ('any-user' and/or 'any-group'). Such statements collapse the tenancy's least-privilege boundary and give an attacker who compromises any single low-value identity an immediate path to the resources covered by the policy.

## Response

Manual steps: OCI IAM Policy - Rewrite the policy statement(s) to target a specific group or dynamic group instead of 'any-user' / 'any-group': Sign in to the OCI Console and open Identity & Security > Policies. Select the compartment that owns the policy {entity} and open it. Click Edit Policy Statements and locate each statement whose subject is any-user or any-group (including Allow, Admit, Endorse, or Define statements). Replace any-user or any-group with a specific group or dynamic group (e.g., Allow group Admins to ...), or add a where clause that constrains the grant to a specific resource, compartment, or request context. Save the policy and verify that dependent workloads still function under the narrowed permissions.
