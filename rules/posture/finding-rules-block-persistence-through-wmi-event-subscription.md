# Block persistence through WMI event subscription
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000528
FType: Persistence through WMI event subscription is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-persistence-through-wmi-event-subscription

## Description

Block persistence through WMI event subscription to prevent unauthorized persistence mechanisms. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
