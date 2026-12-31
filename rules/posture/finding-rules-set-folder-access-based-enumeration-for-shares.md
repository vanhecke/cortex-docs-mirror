# Set folder access-based enumeration for shares
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000552
FType: Folder access-based enumeration for shares is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-folder-access-based-enumeration-for-shares

## Description

Set folder access-based enumeration for shares to ensure users can only see files and folders they have permission to access. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
