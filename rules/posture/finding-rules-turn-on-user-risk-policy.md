# Turn on User Risk Policy
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000254
FType: User Risk Policy is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-user-risk-policy

## Description

With the user risk policy turned on Azure Active Directory detects the probability that a user account has been compromised. As an administrator you can configure a user risk conditional access policy to automatically respond to a specific user risk level. For example you can block access to your resources or require a password change to get a user account back into a clean state. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Turn on User Risk Policy”. Click on the tab titled “Implementation” for remediation instructions.
