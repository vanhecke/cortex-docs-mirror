# AWS IAM Role has role chaining permissions to admin
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_ROLE
Clouds: AWS
GenFinding: no
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-role-has-role-chaining-permissions-to-admin

## Description

Identifies AWS IAM Roles that can assume (impersonate) another IAM Role which has Administrative permissions. This one-hop role chaining creates a privilege escalation path where compromising the source role grants administrative access through the destination role. Such configurations should be reviewed to ensure they follow the principle of least privilege.

## Remediation

AWS: AWS IAM Role - Remove the source role from the destination role's trust policy
