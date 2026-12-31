# Set User Account Control (UAC) to automatically deny elevation requests
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000531
FType: User Account Control (UAC) to automatically deny elevation requests is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-user-account-control-uac-to-automatically-deny-elevation-requests

## Description

Set User Account Control (UAC) to automatically deny elevation requests to increase security. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
