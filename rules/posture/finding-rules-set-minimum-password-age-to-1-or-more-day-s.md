# Set 'Minimum password age' to '1 or more day(s)'
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000543
FType: Minimum password age' to '1 or more day(s) is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-minimum-password-age-to-1-or-more-day-s

## Description

Set the minimum password age to 1 or more days to prevent frequent password changes. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
