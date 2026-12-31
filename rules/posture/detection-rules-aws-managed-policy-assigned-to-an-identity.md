# AWS Managed Policy Assigned to an Identity
Sev: Low
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_GROUP; AWS_IAM_ROLE; AWS_IAM_USER
Clouds: AWS
GenFinding: no
Tactic: TA0040 (TA0040)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-managed-policy-assigned-to-an-identity

## Description

Identifies AWS Managed Policy which have excessive permissions assigned to an identity. Excessive policies grant extensive access to the environment and are generally not required. Granting these permissions to an identity unnecessarily increases the blast radius in case of a compromise.

## Remediation

Manual steps: AWS IAM Role, AWS IAM User, AWS IAM Group - Detach the excessive managed policy from the identity: Navigate to the IAM dashboard in the AWS Management Console. In the left navigation pane, select Users, Roles, or User groups and open the affected identity. Open the Permissions tab and locate the AWS managed policy that grants the excessive permissions. Select the policy and click Remove to detach it from the identity. Attach a least-privilege policy that grants only the permissions required for the workload.
