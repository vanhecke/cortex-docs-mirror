# Enable password minimum length for Citrix
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000355
FType: Password minimum length for Citrix is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-password-minimum-length-for-citrix

## Description

Require a minimum password length for Citrix accounts to ensure stronger passwords and enhance security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Password Requirements". In "Requirements" set at least 8 in password minimum characters.
