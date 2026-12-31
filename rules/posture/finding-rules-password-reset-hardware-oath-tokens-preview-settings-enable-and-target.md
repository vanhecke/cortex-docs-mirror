# Password reset - Hardware OATH tokens (Preview) settings - Enable and Target
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001362
FType: Password reset - Hardware OATH tokens (Preview) settings - Enable and Target is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-hardware-oath-tokens-preview-settings-enable-and-target

## Description

Hardware OATH tokens are physical devices that use the OATH TOTP standard and a secret key to generate 6-digit codes used to authenticate. This policy control specifically manages the ability to register and use Hardware OATH tokens. Recommended Value: Should be equal to [ HardwareOath,enabled ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Hardware OATH tokens". Toggle the "Enable" button under "Enable and Targets" to enable. Click on "Save".
