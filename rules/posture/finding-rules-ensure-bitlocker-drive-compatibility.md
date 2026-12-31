# Ensure BitLocker drive compatibility
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000510
FType: BitLocker drive compatibility is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-bitlocker-drive-compatibility

## Description

Ensure BitLocker drive compatibility to prevent any issues with encrypted drives. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
