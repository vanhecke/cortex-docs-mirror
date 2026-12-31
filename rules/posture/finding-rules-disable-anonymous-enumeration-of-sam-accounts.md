# Disable 'Anonymous enumeration of SAM accounts'
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000599
FType: Anonymous enumeration of SAM accounts is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-anonymous-enumeration-of-sam-accounts

## Description

Disable 'Anonymous enumeration of SAM accounts' to protect sensitive Security Accounts Manager (SAM) data from being accessed anonymously. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
