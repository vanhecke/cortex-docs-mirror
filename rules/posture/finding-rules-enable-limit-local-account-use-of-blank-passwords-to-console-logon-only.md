# Enable 'Limit local account use of blank passwords to console logon only'
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000602
FType: Limit local account use of blank passwords to console logon only is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-limit-local-account-use-of-blank-passwords-to-console-logon-only

## Description

Enable 'Limit local account use of blank passwords to console logon only' to restrict the use of blank passwords to physical console logons, enhancing security. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
