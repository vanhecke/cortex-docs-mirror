# Block process creations originating from PSExec and WMI commands
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000525
FType: Process creations originating from PSExec and WMI commands is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-process-creations-originating-from-psexec-and-wmi-commands

## Description

Block process creations originating from PSExec and WMI commands to prevent remote execution attacks. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
