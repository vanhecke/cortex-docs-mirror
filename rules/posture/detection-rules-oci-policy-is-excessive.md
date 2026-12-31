# OCI Policy is Excessive
Sev: Low
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: OCI_IAM_POLICY
Clouds: OCI
GenFinding: no
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-policy-is-excessive

## Description

Identifies OCI policies that contain excessive statements. Such statements commonly use broad verbs such as the any-resource keyword. Every principal the policy grants to inherits that access, increasing the blast radius if any of them is compromised.

## Remediation

Manual steps: OCI IAM Policy - Restrict the excessive statements in the OCI policy: Sign in to the OCI Console and open Identity & Security > Policies. Select the compartment that contains {entity}, and open the policy. Click Edit Policy Statements and review the statements flagged as excessive. Narrow each statement to the least privilege required - replace broad verbs such as manage with read or use, replace all-resources with the specific resource type, scope the statement to a specific compartment instead of the tenancy, and replace any any-user grant with a specific group or dynamic group. Remove any statement that is no longer required, and click Save Changes.
