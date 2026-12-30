# AWS IAM Role has role chaining permissions to admin

ID: posture/detection-rules-aws-iam-role-has-role-chaining-permissions-to-admin
Severity: High
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies AWS IAM Roles that can assume (impersonate) another IAM Role which has Administrative permissions. This one-hop role chaining creates a privilege escalation path where compromising the source role grants administrative access through the destination role. Such configurations should be reviewed to ensure they follow the principle of least privilege.

## Response

AWS: AWS IAM Role - Remove the source role from the destination role's trust policy
