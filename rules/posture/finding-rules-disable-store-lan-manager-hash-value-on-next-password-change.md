# Disable 'Store LAN Manager hash value on next password change'
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000596
FType: Store LAN Manager hash value on next password change is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-store-lan-manager-hash-value-on-next-password-change

## Description

Disable 'Store LAN Manager hash value on next password change' to prevent storing password hashes in a less secure format. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
