# Disallow offline access to shares
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000549
FType: Disallow offline access to shares is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disallow-offline-access-to-shares

## Description

Disallow offline access to shares to prevent unauthorized access to shared resources. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
