# Block all Office applications from creating child processes
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000517
FType: All Office applications from creating child processes is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-all-office-applications-from-creating-child-processes

## Description

Block all Office applications from creating child processes to prevent malicious activities. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
