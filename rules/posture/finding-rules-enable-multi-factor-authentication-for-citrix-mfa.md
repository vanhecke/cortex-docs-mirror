# Enable multi-factor authentication for Citrix (MFA)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-multi-factor-authentication-for-citrix-mfa

## Description

Enable MFA to increase account security by requiring multiple forms of verification. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Login & Security Policy". In "Two-step verification" set the option on.
