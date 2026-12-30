# Entra ID User with Built-In Role at Management Group Level Lacks MFA

ID: posture/detection-rules-entra-id-user-with-built-in-role-at-management-group-level-lacks-mfa
Severity: High
Type: Detection
MITRE: T1586 (T1586) (T1586)
Tactics: TA0042 (TA0042) (TA0042)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies users which are granted built-in roles at the management group level and do not have a multi-factor method enabled. Sensitive accounts such as those with administrative permissions are considered high value to attackers and tend to be targeted. As such, these accounts, when not safeguarded by an additional authentication factor, have a higher chance of successful compromise, which would result in the adversary gaining administrative permissions within the environment.

## Response

AZURE: Azure Active Directory User - Remove the Azure AD User from groups that grant built-in roles, Revoke role assignments from the Azure AD User, Enforce Entra ID user to use MFA
