# Password reset - SMS settings - Enable and Target
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001355
FType: Password reset - SMS settings - Enable and Target is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-sms-settings-enable-and-target

## Description

This authentication method delivers a one-time code via SMS to a user's phone, and the user then inputs that code to sign-in. SMS is usable for multi-factor authentication and Self-Service Password Reset; it can also be configured to be used as a first factor. Recommended Value: Should be equal to [ Sms,disabled ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "SMS". Toggle the "Enable" button under "Enable and Targets" to disable. Click on "Save".
