# Block execution of potentially obfuscated scripts
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000520
FType: Execution of potentially obfuscated scripts is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-execution-of-potentially-obfuscated-scripts

## Description

Block the execution of potentially obfuscated scripts to prevent malicious script execution. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
