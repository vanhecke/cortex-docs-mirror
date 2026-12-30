# User with Administrative Permissions Lacks MFA

ID: posture/detection-rules-user-with-administrative-permissions-lacks-mfa
Severity: High
Type: Detection
MITRE: T1586 (T1586) (T1586)
Tactics: TA0042 (TA0042) (TA0042)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies users with Administrative permissions and no Multi-Factor Authentication. Sensitive accounts such as those with administrative permissions are considered high value to attackers and tend to be targeted. As such, these accounts, when not safeguarded by an additional authentication factor, have a higher chance of successful compromise, which would result in the adversary gaining administrative permissions within the environment.

## Response

AZURE: Azure Active Directory User - Remove the Azure AD User from groups that grant administrative permissions, Revoke role assignments from the Entra ID User, Enforce Entra ID user to use MFA AWS: AWS IAM User - Remove administrative permissions from the User, Enforce AWS IAM User to use MFA GCP: Google Domain Users - Remove permissions from the user, Enforce users to use MFA OCI: OCI IAM User - Remove the OCI User from groups that grant administrative permissions, Enforce OCI User to use MFA via Sign-on Policy
