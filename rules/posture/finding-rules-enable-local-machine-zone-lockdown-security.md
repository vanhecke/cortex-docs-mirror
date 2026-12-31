# Enable 'Local Machine Zone Lockdown Security'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000619
FType: Local Machine Zone Lockdown Security is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-local-machine-zone-lockdown-security

## Description

Enable 'Local Machine Zone Lockdown Security' to enforce strict security settings for local machine zones, reducing attack surfaces. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
