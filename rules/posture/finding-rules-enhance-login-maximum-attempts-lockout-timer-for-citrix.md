# Enhance 'login maximum attempts' - Lockout timer for Citrix
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000353
FType: Enhance 'login maximum attempts' - Lockout timer for Citrix is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enhance-login-maximum-attempts-lockout-timer-for-citrix

## Description

Set a lockout timer after a specified number of failed login attempts in Citrix to prevent brute force attacks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Login & Security Policy". In "Account lock-out configuration" and set at least three hundred in "failed log in attempts".
