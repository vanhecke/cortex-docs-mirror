# Set account lockout threshold to 5 or lower in macOS
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000565
FType: Account lockout threshold to 5 or lower in macOS is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-account-lockout-threshold-to-5-or-lower-in-macos

## Description

Set account lockout threshold to 5 or lower in macOS to mitigate the risk of brute force login attempts. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
