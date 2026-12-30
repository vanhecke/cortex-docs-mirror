# User with Secrets Management Permissions Lacks MFA

ID: posture/detection-rules-user-with-secrets-management-permissions-lacks-mfa
Severity: Medium
Type: Detection
MITRE: T1586 (T1586) (T1586)
Tactics: TA0042 (TA0042) (TA0042)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies users with Secrets Management permissions and no Multi-Factor Authentication. Sensitive accounts such as those with permissions to manage secrets are considered high value to attackers and tend to be targeted. As such, these accounts, when not safeguarded by an additional authentication factor, have a higher chance of successful compromise, which would result in the adversary gaining administrative permissions within the environment.

## Response

AZURE: Azure Active Directory User - Remove the Azure AD User from groups that grant Secret Management permissions, Revoke role assignments from the Entra ID User, Enforce Entra ID user to use MFA AWS: AWS IAM User - Remove Secret Management permissions from the User, Enforce AWS IAM User to use MFA GCP: Google Domain Users - Remove permissions from the user, Enforce users to use MFA
