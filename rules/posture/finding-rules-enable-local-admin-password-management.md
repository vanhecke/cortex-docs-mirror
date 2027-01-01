# Enable Local Admin password management
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000615
FType: Local Admin password management is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-local-admin-password-management

## Description

Enable Local Admin password management to ensure secure handling and management of local administrator passwords. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
