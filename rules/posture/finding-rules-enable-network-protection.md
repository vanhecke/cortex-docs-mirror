# Enable 'Network Protection'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000626
FType: Network Protection is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-network-protection

## Description

Enable 'Network Protection' to block connections to malicious or risky network resources. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
