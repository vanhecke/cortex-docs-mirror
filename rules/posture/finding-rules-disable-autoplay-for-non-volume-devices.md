# Disable 'Autoplay for non-volume devices'
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000598
FType: Autoplay for non-volume devices is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-autoplay-for-non-volume-devices

## Description

Disable 'Autoplay for non-volume devices' to prevent automatic execution of potentially harmful content from non-volume devices. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
