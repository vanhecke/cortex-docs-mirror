# User with Excessive Policy Lacks MFA
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_USER; AZURE_ACTIVE_DIRECTORY_USER; GOOGLE_DOMAIN_USERS
Clouds: AWS; AZURE; GCP
FID: 40005020
FType: User with Excessive Policy lacks MFA found
GenFinding: yes
Tactic: TA0042 (TA0042)
Tech: T1586 (T1586)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-excessive-policy-lacks-mfa

## Description

Identifies users which are assigned an excessive policy and lack MFA. This could allow an initial access vector to potential adversaries, granting them excessive permissions, enhancing the blast radius.

## Remediation

AZURE: Azure Active Directory User - Remove the Azure AD User from groups that grant excessive permissions, Revoke role assignments from the Entra ID User, Enforce Entra ID user to use MFA AWS: AWS IAM User - Remove excessive permissions from the User, Enforce AWS IAM User to use MFA GCP: Google Domain Users - Remove permissions from the user, Enforce users to use MFA
