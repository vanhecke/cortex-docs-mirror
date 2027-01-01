# Disable 'Insecure guest logons' in SMB
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000534
FType: Insecure guest logons' in SMB is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-insecure-guest-logons-in-smb

## Description

Disable insecure guest logons in SMB to prevent unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
