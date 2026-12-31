# Disable the built-in Administrator account
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000538
FType: Built-in Administrator account usage found (Office365)
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-the-built-in-administrator-account

## Description

Disable the built-in Administrator account to reduce attack surface. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
