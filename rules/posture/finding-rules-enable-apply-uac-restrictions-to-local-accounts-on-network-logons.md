# Enable 'Apply UAC restrictions to local accounts on network logons'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000577
FType: Apply UAC restrictions to local accounts on network logons is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-apply-uac-restrictions-to-local-accounts-on-network-logons

## Description

Enable 'Apply UAC restrictions to local accounts on network logons' to increase security by applying User Account Control (UAC) restrictions to local accounts during network logins. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
