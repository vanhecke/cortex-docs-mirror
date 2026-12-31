# Password reset - Voice call settings - Enable and Target
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001364
FType: Password reset - Voice call settings - Enable and Target is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-voice-call-settings-enable-and-target

## Description

This authentication method places a phone call to a user which the user must then approve using the telephone keypad. Learn more. Voice call is not usable as a first-factor authentication method. Recommended Value: Should be equal to [ Voice,disabled ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Voice call". Toggle the "Enable" button under "Enable and Targets" to disable. Click on "Save".
