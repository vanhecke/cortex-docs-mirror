# Enable multi-factor authentication for Zoom
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-multi-factor-authentication-for-zoom

## Description

Enable multi-factor authentication for Zoom to provide an additional layer of security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Sign in to the Zoom Dashboard In the navigation menu, click Advanced, then Security. Make sure the Sign in with Two-Factor Authentication option is enabled. Select All users in your account. This will enable Two-Factor Authentication for all users. Click ‘Save’ to confirm your 2FA settings.
