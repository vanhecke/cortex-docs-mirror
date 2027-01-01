# Set 'Account lockout threshold' to 1-10 invalid login attempts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000556
FType: Account lockout threshold' to 1-10 invalid login attempts is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-account-lockout-threshold-to-1-10-invalid-login-attempts

## Description

Set 'Account lockout threshold' to 1-10 invalid login attempts to protect accounts from brute force attacks by limiting the number of login attempts. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
