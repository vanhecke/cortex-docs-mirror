# Enable password minimum special characters for Citrix
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000357
FType: Password minimum special characters for Citrix is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-password-minimum-special-characters-for-citrix

## Description

Require a minimum number of special characters in Citrix passwords to enhance password strength. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Password Requirements". In "Requirements" set at least 1 in special characters.
