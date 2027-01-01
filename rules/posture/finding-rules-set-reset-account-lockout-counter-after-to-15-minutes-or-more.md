# Set 'Reset account lockout counter after' to 15 minutes or more
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000554
FType: Reset account lockout counter after' to 15 minutes or more is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-reset-account-lockout-counter-after-to-15-minutes-or-more

## Description

Set 'Reset account lockout counter after' to 15 minutes or more to ensure that failed login attempt counters reset after a specified period. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
