# User with Secrets Management Permissions Lacks MFA
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_USER; AZURE_ACTIVE_DIRECTORY_USER; GOOGLE_DOMAIN_USERS
Clouds: AWS; AZURE; GCP
FID: 40005019
FType: User with Secrets Management Permissions Lacks MFA found
GenFinding: yes
Tactic: TA0042 (TA0042)
Tech: T1586 (T1586)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-secrets-management-permissions-lacks-mfa

## Description

Identifies users with Secrets Management permissions and no Multi-Factor Authentication. Sensitive accounts such as those with permissions to manage secrets are considered high value to attackers and tend to be targeted. As such, these accounts, when not safeguarded by an additional authentication factor, have a higher chance of successful compromise, which would result in the adversary gaining administrative permissions within the environment.

## Remediation

AZURE: Azure Active Directory User - Remove the Azure AD User from groups that grant Secret Management permissions, Revoke role assignments from the Entra ID User, Enforce Entra ID user to use MFA AWS: AWS IAM User - Remove Secret Management permissions from the User, Enforce AWS IAM User to use MFA GCP: Google Domain Users - Remove permissions from the user, Enforce users to use MFA
