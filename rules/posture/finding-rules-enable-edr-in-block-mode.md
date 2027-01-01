# Enable EDR in block mode
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000492
FType: EDR in block mode is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-edr-in-block-mode

## Description

Enable EDR (Endpoint Detection and Response) in block mode to automatically block malicious activities. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
