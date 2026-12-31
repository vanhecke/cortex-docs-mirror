# Enable 'Require domain users to elevate when setting a network's location'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000583
FType: Require domain users to elevate when setting a network's location is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-require-domain-users-to-elevate-when-setting-a-network-s-location

## Description

Enable 'Require domain users to elevate when setting a network's location' to ensure that network location changes are performed by users with elevated permissions. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
