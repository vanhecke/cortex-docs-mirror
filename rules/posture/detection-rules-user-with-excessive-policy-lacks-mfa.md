# User with Excessive Policy Lacks MFA

ID: posture/detection-rules-user-with-excessive-policy-lacks-mfa
Severity: High
Type: Detection
MITRE: T1586 (T1586) (T1586)
Tactics: TA0042 (TA0042) (TA0042)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies users which are assigned an excessive policy and lack MFA. This could allow an initial access vector to potential adversaries, granting them excessive permissions, enhancing the blast radius.

## Response

AZURE: Azure Active Directory User - Remove the Azure AD User from groups that grant excessive permissions, Revoke role assignments from the Entra ID User, Enforce Entra ID user to use MFA AWS: AWS IAM User - Remove excessive permissions from the User, Enforce AWS IAM User to use MFA GCP: Google Domain Users - Remove permissions from the user, Enforce users to use MFA
