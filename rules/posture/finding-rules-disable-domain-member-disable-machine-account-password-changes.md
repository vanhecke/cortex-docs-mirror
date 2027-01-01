# Disable 'Domain member: Disable machine account password changes'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000548
FType: Disable machine account password changes' is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-domain-member-disable-machine-account-password-changes

## Description

Disable Domain member: Disable machine account password changes to maintain secure passwords. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
