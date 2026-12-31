# Enhance 'login maximum attempts' - Number of attempts for Citrix
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000354
FType: Enhance 'login maximum attempts' - Number of attempts for Citrix is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enhance-login-maximum-attempts-number-of-attempts-for-citrix

## Description

Limit the number of login attempts allowed before locking the account in Citrix to prevent unauthorized access through repeated attempts. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Login & Security Policy". In "Account lock-out configuration" and set at least five in "failed log in attempts".
