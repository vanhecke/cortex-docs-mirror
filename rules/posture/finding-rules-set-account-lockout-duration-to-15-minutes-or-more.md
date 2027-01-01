# Set 'Account lockout duration' to 15 minutes or more
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000553
FType: Account lockout duration' to 15 minutes or more is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-account-lockout-duration-to-15-minutes-or-more

## Description

Set 'Account lockout duration' to 15 minutes or more to prevent brute force attacks by locking accounts after multiple failed login attempts. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
