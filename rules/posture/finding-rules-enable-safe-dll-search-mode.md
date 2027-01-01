# Enable 'Safe DLL Search Mode'
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000530
FType: Safe DLL Search Mode is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-safe-dll-search-mode

## Description

Enable Safe DLL Search Mode to prevent DLL injection attacks. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
