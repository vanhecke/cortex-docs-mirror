# Fix unquoted service path for Windows services
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000535
FType: Fix unquoted service path for Windows services is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/fix-unquoted-service-path-for-windows-services

## Description

Fix unquoted service paths for Windows services to prevent path manipulation attacks. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
