# Disable 'WDigest Authentication'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000581
FType: WDigest Authentication is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-wdigest-authentication

## Description

Disable 'WDigest Authentication' to prevent the storage of credentials in a way that could be easily compromised. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
