# Disable 'Enumerate administrator accounts on elevation'
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000533
FType: Enumerate administrator accounts on elevation is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-enumerate-administrator-accounts-on-elevation

## Description

Disable the enumeration of administrator accounts on elevation to enhance security. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
