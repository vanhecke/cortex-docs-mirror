# Disable 'Always install with elevated privileges'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000597
FType: Always install with elevated privileges is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-always-install-with-elevated-privileges

## Description

Disable 'Always install with elevated privileges' to prevent installations that could lead to security vulnerabilities. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
