# Block executable files from running unless they meet a prevalence, age, or trusted list criterion
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000522
FType: Executable files from running unless they meet a prevalence, age, or trusted list criterion is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-executable-files-from-running-unless-they-meet-a-prevalence-age-or-trusted-list-criterion

## Description

Block executable files from running unless they meet a prevalence, age, or trusted list criterion to ensure file safety. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
