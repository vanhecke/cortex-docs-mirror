# OCI User is Identity Domain Administrator without MFA

ID: posture/detection-rules-oci-user-is-identity-domain-administrator-without-mfa
Severity: High
Type: Detection
MITRE: T1586 (T1586) (T1586)
Tactics: TA0042 (TA0042) (TA0042)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies OCI IAM users who are assigned the Identity Domain Administrator app role and do not have Multi-Factor Authentication (MFA) enabled. The Identity Domain Administrator role grants extensive administrative permissions over the identity domain, including the ability to manage users, groups, policies, and security settings. Without MFA, these accounts are more susceptible to credential-based attacks, and if compromised, an adversary could gain full administrative control over the identity domain.

## Response

OCI: OCI IAM User - Enforce MFA for the OCI IAM User, Remove the Identity Domain Administrator role from the user
