# User with Administrative Permissions Has Active Access Keys Which Are Unused Over 90 Days

ID: posture/detection-rules-user-with-administrative-permissions-has-active-access-keys-which-are-unused-over-90-days
Severity: High
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies users which are granted Administrative permissions and have active access keys that were unused for over 90 days. This introduces unnecessary risk to the environment, adding a potential avenue for initial access to be exploited by adversaries.

## Response

AWS: AWS IAM User - Disable inactive IAM User access keys
