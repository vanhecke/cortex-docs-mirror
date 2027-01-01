# Disable the local storage of passwords and credentials
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000623
FType: Local storage of passwords and credentials is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-the-local-storage-of-passwords-and-credentials

## Description

Disable the local storage of passwords and credentials to prevent them from being stored insecurely on the system. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
