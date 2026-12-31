# Enable password expiration policies for Citrix
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000358
FType: Password expiration policies for Citrix is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-password-expiration-policies-for-citrix

## Description

Implement password expiration policies for Citrix accounts to compel users to change their passwords periodically, enhancing security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Password Requirements". In "Requirements" set at least 90 in "The password expires after".
