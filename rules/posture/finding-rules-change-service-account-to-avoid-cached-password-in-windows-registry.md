# Change service account to avoid cached password in windows registry
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000537
FType: Change service account to avoid cached password in windows registry is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/change-service-account-to-avoid-cached-password-in-windows-registry

## Description

Change the service account to avoid cached passwords in the Windows registry to prevent credential theft. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
