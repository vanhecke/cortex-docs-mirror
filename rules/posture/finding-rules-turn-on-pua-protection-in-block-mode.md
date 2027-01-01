# Turn on PUA protection in block mode
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000496
FType: PUA protection in block mode is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-pua-protection-in-block-mode

## Description

Enable PUA (Potentially Unwanted Application) protection in block mode to prevent unwanted software. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
