# Block Office applications from injecting code into other processes
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000518
FType: Office applications from injecting code into other processes is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-office-applications-from-injecting-code-into-other-processes

## Description

Block Office applications from injecting code into other processes to prevent exploits. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
