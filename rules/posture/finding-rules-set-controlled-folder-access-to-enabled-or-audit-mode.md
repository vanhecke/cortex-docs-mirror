# Set controlled folder access to enabled or audit mode
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000500
FType: Controlled folder access to enabled or audit mode is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-controlled-folder-access-to-enabled-or-audit-mode

## Description

Set controlled folder access to enabled or audit mode to protect files from unauthorized changes. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
