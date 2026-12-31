# Encrypt all BitLocker-supported drives
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000508
FType: Encrypt all BitLocker-supported drives is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/encrypt-all-bitlocker-supported-drives

## Description

Encrypt all BitLocker-supported drives to protect data from unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
