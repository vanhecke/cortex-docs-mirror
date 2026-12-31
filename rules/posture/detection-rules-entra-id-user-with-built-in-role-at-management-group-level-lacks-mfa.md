# Entra ID User with Built-In Role at Management Group Level Lacks MFA
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AZURE_ACTIVE_DIRECTORY_USER
Clouds: AZURE
FID: 40005016
FType: Entra ID User with Built-In Role at Management Group Level Lacks MFA found
GenFinding: yes
Tactic: TA0042 (TA0042)
Tech: T1586 (T1586)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/entra-id-user-with-built-in-role-at-management-group-level-lacks-mfa

## Description

Identifies users which are granted built-in roles at the management group level and do not have a multi-factor method enabled. Sensitive accounts such as those with administrative permissions are considered high value to attackers and tend to be targeted. As such, these accounts, when not safeguarded by an additional authentication factor, have a higher chance of successful compromise, which would result in the adversary gaining administrative permissions within the environment.

## Remediation

AZURE: Azure Active Directory User - Remove the Azure AD User from groups that grant built-in roles, Revoke role assignments from the Azure AD User, Enforce Entra ID user to use MFA
