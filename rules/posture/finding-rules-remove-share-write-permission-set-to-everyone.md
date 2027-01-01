# Remove share write permission set to ‘Everyone’
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000550
FType: Remove share write permission set to ‘Everyone’ is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/remove-share-write-permission-set-to-everyone

## Description

Remove share write permissions set to ‘Everyone’ to control write access. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
