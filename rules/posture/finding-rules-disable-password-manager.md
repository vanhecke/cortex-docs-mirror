# Disable 'Password Manager'
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000512
FType: Password Manager is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-password-manager

## Description

Disable the Password Manager to prevent the storage of sensitive information in the browser. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
