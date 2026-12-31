# Require MFA for all users
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000267
FType: MFA for all users is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-mfa-for-all-users

## Description

Ensure all users can complete multi-factor authentication for secure access. Multi-factor authentication (MFA) helps protect devices and data that are accessible to these users. Adding more authentication methods such as the Microsoft Authenticator app or a phone number increases the level of protection if one factor is compromised. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Requiring MFA for all users”. Click on the tab titled “Implementation” for remediation instructions.
