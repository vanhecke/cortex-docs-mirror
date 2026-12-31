# Block Adobe Reader from creating child processes
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000527
FType: Adobe Reader from creating child processes is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-adobe-reader-from-creating-child-processes

## Description

Block Adobe Reader from creating child processes to prevent potential exploits. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
