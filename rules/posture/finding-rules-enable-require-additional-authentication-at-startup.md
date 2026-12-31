# Enable 'Require additional authentication at startup'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000593
FType: Require additional authentication at startup is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-require-additional-authentication-at-startup

## Description

Enable 'Require additional authentication at startup' to add an extra layer of security during system startup. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
