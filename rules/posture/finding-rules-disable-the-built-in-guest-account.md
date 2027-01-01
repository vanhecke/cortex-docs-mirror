# Disable the built-in Guest account
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000539
FType: Enabled built-in guest account configuration found (Office365)
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-the-built-in-guest-account

## Description

Disable the built-in Guest account to enhance security. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
