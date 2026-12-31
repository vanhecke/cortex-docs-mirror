# AWS Policy with Excessive Permissions
Sev: Low
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_GROUP; AWS_IAM_POLICY; AWS_IAM_ROLE; AWS_IAM_USER
Clouds: AWS
GenFinding: no
Tactic: TA0040 (TA0040)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-policy-with-excessive-permissions

## Description

Identifies AWS Policy which have excessive permissions. Excessive policies grant extensive access to the environment and are generally not required. Granting these permissions to an identity unnecessarily increases the blast radius in case of a compromise.

## Remediation

Manual steps: AWS IAM Role, AWS IAM User, AWS IAM Group - Restrict the permissions granted by the identity's inline policy: Navigate to the IAM dashboard in the AWS Management Console. In the left navigation pane, select Users, Roles, or User groups and open the affected identity. Open the Permissions tab, expand Permissions policies, and locate the inline policy that grants the excessive permissions. Select the inline policy and click Edit. Remove the unnecessary actions, resources, and wildcard (*) statements so that only the permissions required for the workload remain. Review and click Save changes to apply the least-privilege inline policy. AWS IAM Policy - Restrict the permissions granted by the customer managed policy: Navigate to the IAM dashboard in the AWS Management Console. In the left navigation pane, select Policies and open the customer managed policy that grants the excessive permissions. Open the Permissions tab and select Edit. Remove the unnecessary actions, resources, and wildcard (*) statements so that only the permissions required for the workload remain. Click Next, review the changes, and click Save changes to publish a new policy version with least-privilege permissions.
