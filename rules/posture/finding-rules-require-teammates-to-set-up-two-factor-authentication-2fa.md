# Require teammates to set up two-factor authentication (2FA)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: INTERCOM_ACCOUNT
FID: 160003025
FType: Teammates to set up two-factor authentication (2FA) is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-teammates-to-set-up-two-factor-authentication-2fa

## Description

Require two-factor authentication (2FA) when you sign into your own Intercom account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' at the bottom left corner. Click on the 'Workspace' dropdown from the extended left panel. Click on 'Security'. Navigate to 'workspace' tab. Navigate to the 'Authentication methods' section. Select the suggested value for the 'Require teammates to set up two-factor authentication (2FA)' toggle button.
