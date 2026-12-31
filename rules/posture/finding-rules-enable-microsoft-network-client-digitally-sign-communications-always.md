# Enable 'Microsoft network client: Digitally sign communications (always)'
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000625
FType: Digitally sign communications (always)' is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-microsoft-network-client-digitally-sign-communications-always

## Description

Enable 'Microsoft network client: Digitally sign communications (always)' to ensure that all network communications are digitally signed, enhancing data integrity. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
