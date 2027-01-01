# Disable 'Autoplay' for all drives
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000600
FType: Autoplay' for all drives is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-autoplay-for-all-drives

## Description

Disable 'Autoplay' for all drives to prevent automatic execution of potentially harmful content from all removable drives. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
