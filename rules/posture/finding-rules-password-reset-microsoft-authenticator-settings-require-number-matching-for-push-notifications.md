# Password reset - Microsoft Authenticator settings - Require number matching for push notifications
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001354
FType: Password reset - Microsoft Authenticator settings - Require number matching for push notifications is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-microsoft-authenticator-settings-require-number-matching-for-push-notifications

## Description

This feature has been enabled for all users of the Microsoft Authenticator. Recommended Value: Should be equal to [ enabled ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Microsoft Authenticator". Click on "Configure" tab. Select "Enabled" from dropdown "Require number matching for push notifications". Click on "Save".
