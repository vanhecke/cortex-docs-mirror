# Set default behavior for 'AutoRun' to 'Enabled: Do not execute any autorun commands'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000601
FType: Do not execute any autorun commands' is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-default-behavior-for-autorun-to-enabled-do-not-execute-any-autorun-commands

## Description

Set default behavior for 'AutoRun' to 'Enabled: Do not execute any autorun commands' to prevent automatic execution of potentially harmful software from removable media. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
