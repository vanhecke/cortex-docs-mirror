# Set 'Enforce password history' to '24 or more password(s)'
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000541
FType: Enforce password history' to '24 or more password(s) is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-enforce-password-history-to-24-or-more-password-s

## Description

Set enforce password history to 24 or more passwords to prevent password reuse. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
