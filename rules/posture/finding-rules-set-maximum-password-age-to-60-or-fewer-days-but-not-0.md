# Set 'Maximum password age' to '60 or fewer days, but not 0'
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000542
FType: Maximum password age' to '60 or fewer days, but not 0 is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-maximum-password-age-to-60-or-fewer-days-but-not-0

## Description

Set the maximum password age to 60 or fewer days to ensure regular password changes. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
