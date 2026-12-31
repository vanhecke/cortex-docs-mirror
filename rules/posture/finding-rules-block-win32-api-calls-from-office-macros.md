# Block Win32 API calls from Office macros
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000521
FType: Win32 API calls from Office macros is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-win32-api-calls-from-office-macros

## Description

Block Win32 API calls from Office macros to prevent macro-based attacks. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
