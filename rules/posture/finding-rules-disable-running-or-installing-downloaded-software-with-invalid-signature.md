# Disable running or installing downloaded software with invalid signature
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000610
FType: Running or installing downloaded software with invalid signature is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-running-or-installing-downloaded-software-with-invalid-signature

## Description

Disable running or installing downloaded software with an invalid signature to ensure only verified software is executed, enhancing system security. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
