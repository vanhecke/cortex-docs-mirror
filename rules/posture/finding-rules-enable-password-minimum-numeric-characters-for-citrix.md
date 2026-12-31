# Enable password minimum numeric characters for Citrix
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000356
FType: Password minimum numeric characters for Citrix is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-password-minimum-numeric-characters-for-citrix

## Description

Enforce a minimum number of numeric characters in Citrix passwords to increase password complexity. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Password Requirements". In "Requirements" set at least 1 in number characters.
