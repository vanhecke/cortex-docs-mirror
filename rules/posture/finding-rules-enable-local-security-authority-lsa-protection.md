# Enable 'Local Security Authority (LSA) protection'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000515
FType: Local Security Authority (LSA) protection is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-local-security-authority-lsa-protection

## Description

Enable Local Security Authority (LSA) protection to prevent credential dumping. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
